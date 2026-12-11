# 使い方の説明画像

全ての文字に IPAPGothic（`ipagp.ttf`）を使用。リポジトリのルートで次のコマンドを実行すると、SVG から 1600 × 1000 px の不透明 PNG を再生成できます。

```bash
cd assets/usage-guide
uv run --no-project --python 3.14 --with resvg-py==0.5.0 --with pillow==12.3.0 python -c \
  'from io import BytesIO; from PIL import Image; from resvg_py import svg_to_bytes; Image.open(BytesIO(svg_to_bytes(svg_path="usage-guide.svg"))).convert("RGB").save("usage-guide.png")'
```
