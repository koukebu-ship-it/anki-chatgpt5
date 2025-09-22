# anki-chatgpt5
提供一个可以高效记忆用于单词的anki笔记模板和对应的python与api结合的一键式生成对应单词的卡片制造
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

import os, json, re, time, argparse
from typing import Dict, List, Optional
from dataclasses import dataclass
from dotenv import load_dotenv
from openai import OpenAI

load_dotenv()

DEFAULT_TEXT_MODEL = "gpt-5-mini"
RETRY = 3
OPENAI_TIMEOUT = 60
SLEEP_BETWEEN = 0.2

# 关键：使用“真实 Tab”常量，彻底避免写成字面 \t
SEP = "\x09"  # == real TAB

SYSTEM_PROMPT = """你是一个会中英日混排、为中国用户制作 Anki 单词卡的助理。
必须输出 JSON，字段（注意：没有图片字段）：Word, IPA, SenseCore, SenseOther, VerbBreakdown, Mnemonic, WordFamily, Collocation, ExampleEN, ExampleCN, Synonyms, Tags。
规则：
1) 只在 SenseCore 内出现一次日语（日语翻译最常用义）；其他位置绝不出现日语。
2) 字数控制：
   - SenseCore：格式“<词性> <中文最常用义>；日：<日语>”，紧凑。
   - SenseOther：仅中文，精简，分号分隔；没有就空。
   - VerbBreakdown：若能做词形/构词拆分，用一行解释，<=20字；不能拆则为空。
   - Mnemonic：<=20字，易记即可。
   - WordFamily：每行“单词 词性 中文”，不超过5行；没有就空。
   - Collocation：一个最常用搭配 + 中文（≤10字）。
   - ExampleEN：不长不短且易记；ExampleCN：对应中文。
   - Synonyms：严格5行，每行“英文 中文”。
3) 输出 JSON，不要多余文本。"""

FIELDS_ORDER = [
    "Word","IPA","SenseCore","SenseOther","VerbBreakdown","Mnemonic",
    "WordFamily","Collocation","ExampleEN","ExampleCN","Synonyms","Tags"
]

def get_client() -> OpenAI:
    project = os.environ.get("OPENAI_PROJECT")
    if project:
        return OpenAI(project=project, timeout=OPENAI_TIMEOUT)
    return OpenAI(timeout=OPENAI_TIMEOUT)

def safe_json_loads(text: str) -> Optional[Dict]:
    try:
        return json.loads(text)
    except Exception:
        m = re.search(r'\{[\s\S]*\}', text)
        if m:
            try:
                return json.loads(m.group(0))
            except Exception:
                return None
        return None

def normalize_multiline(s: str) -> str:
    if not s: return ""
    s = s.strip().replace("\r\n","\n").replace("\r","\n")
    s = re.sub(r"\n{2,}", "\n", s)
    return s.replace("\n", "<br>")

def normalize_all(d: Dict) -> Dict:
    out = {}
    for k in FIELDS_ORDER:
        v = d.get(k, "")
        if isinstance(v, list):
            v = "\n".join([str(x) for x in v])
        v = str(v).strip()
        # 防止列内出现“真 Tab”导致列错位；换行转 <br>
        v = v.replace("\t", "  ").replace("\r\n", "\n").replace("\r", "\n")
        if k in ("WordFamily","Synonyms"):
            v = normalize_multiline(v)
        else:
            v = v.replace("\n", "<br>").strip()
        out[k] = v
    return out

def ask_card_json(client: OpenAI, word: str, model: str) -> Dict:
    for attempt in range(1, RETRY+1):
        try:
            print(f"  - text: {word}", flush=True)
            resp = client.responses.create(
                model=model,
                input=[
                    {"role":"system","content":SYSTEM_PROMPT},
                    {"role":"user","content":f"目标单词：{word}\n按规则生成。"}
                ]
            )
            data = safe_json_loads(resp.output_text)
            if not data:
                raise ValueError("模型未返回可解析JSON")
            if not data.get("Word"):
                data["Word"] = word
            return data
        except Exception as e:
            print(f"  ! text error {attempt}/{RETRY}: {e}", flush=True)
            if attempt >= RETRY:
                return {
                    "Word": word, "IPA":"", "SenseCore":"", "SenseOther":"",
                    "VerbBreakdown":"", "Mnemonic":"", "WordFamily":"",
                    "Collocation":"", "ExampleEN":"", "ExampleCN":"",
                    "Synonyms":"", "Tags": f"error:{e}"
                }
            time.sleep(0.6*attempt)

def to_tsv_row(d: Dict) -> str:
    # 用真实 Tab 连接；已在 normalize_all 里清理了列内的 Tab/换行
    return SEP.join((d.get(k, "") or "").strip() for k in FIELDS_ORDER)

@dataclass
class Budget:
    max_words: int = 200

def main():
    ap = argparse.ArgumentParser(description="Make Anki cards (TSV) without images.")
    ap.add_argument("--input", help="词表文件；不提供则用位置参数")
    ap.add_argument("words", nargs="*", help="命令行直接给的词")
    ap.add_argument("--output", required=True, help="输出 TSV 文件")
    ap.add_argument("--model", default=DEFAULT_TEXT_MODEL, help="文本模型（默认 gpt-5-mini）")
    ap.add_argument("--max-words", type=int, default=200, help="最多处理多少个词")
    a = ap.parse_args()

    # 收集词
    items: List[str] = []
    if a.input:
        with open(a.input, "r", encoding="utf-8") as f:
            for line in f:
                # 去除可能的 BOM（U+FEFF）
                w = line.strip().lstrip("\ufeff").rstrip("\ufeff")
                if w:
                    items.append(w)
    # 命令行直给的词也去一下 BOM 与空格
    items.extend([w.strip().lstrip("\ufeff").rstrip("\ufeff") for w in a.words if w.strip()])

    # 去重 & 限额
    seen = set(); words = []
    for w in items:
        lw = w.lower()
        if lw not in seen:
            seen.add(lw)
            words.append(w)
    if len(words) > a.max_words:
        words = words[:a.max_words]

    client = get_client()

    out_rows = []
    total = len(words)
    for idx, word in enumerate(words, start=1):
        word = word.lstrip("\ufeff").rstrip("\ufeff")
        print(f"[{idx}/{total}] {word} ...", flush=True)
        data = ask_card_json(client, word, a.model)
        data = normalize_all(data)
        out_rows.append(to_tsv_row(data))
        time.sleep(SLEEP_BETWEEN)

    # 写出时强制使用 \n 结尾（跨平台一致）
    with open(a.output, "w", encoding="utf-8", newline="\n") as f:
        for r in out_rows:
            f.write(r + "\n")

    print(f"✅ 完成：{len(out_rows)} 词写入 {a.output}")

if __name__ == "__main__":
    main()