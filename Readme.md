# 浮世繪風格圖片 Prompts
> 作業：TAICA GenAI hw12 — 投票三寶 × 浮世繪

---

## 生成成果

| 作品一｜宣傳海報 | 作品二｜學習圖卡 | 作品三｜活動封面 |
|:-:|:-:|:-:|
| ![宣傳海報](<Gemini_Generated_Image_mo8p4smo8p4smo8p (1).jpg>)| ![學習圖卡](<Gemini_Generated_Image_mo8p4smo8p4smo8p (2).jpg>) |  ![活動封面](Gemini_Generated_Image_mo8p4smo8p4smo8p.jpg) |

---

## 固定風格指示

> Generate all images in traditional Japanese **Ukiyo-e woodblock print** style:
> flat bold colors with thick clean outlines, limited palette (indigo blue, vermillion red, ochre, ivory, black),
> woodgrain texture, decorative wave / cloud / pine motifs, brush-stroke Chinese text, traditional geometric border frames.

---

## 作品一｜宣傳海報 🗓

**用途：** 呼籲民眾投票的宣傳海報

```
Ukiyo-e woodblock print style poster. Three essential voting items are 
displayed prominently in the center: a folded voting notification letter 
(投票通知單), a Taiwan national ID card (身分證), and a traditional red 
ink stamp/seal (印章). A noble samurai figure stands beside them in 
a guardian pose. Background features the iconic Great Wave by Hokusai 
and Mount Fuji. Bold Chinese brush-stroke text at the bottom reads 
「帶齊三寶，出門投票！」. Flat bold colors: indigo blue, vermillion red, 
ochre, ivory, black. Thick outlines, woodgrain texture, decorative 
geometric border frame. High contrast, dramatic composition.
```

---

## 作品二｜學習圖卡 🪪

**用途：** 教學用途，說明投票必備物品

```
Ukiyo-e woodblock print style educational card / illustrated encyclopedia 
page (図鑑). Three voting items laid out as labeled diagrams on a scroll: 
a voting notification letter (投票通知單), a Taiwan ID card (身分證), 
and a red seal/stamp (印章). Each item has a decorative label tag with 
Chinese brush-stroke text. Style resembles a traditional Japanese botanical 
or object illustration scroll. Pine branch and cloud motifs as borders. 
Flat colors: indigo, vermillion, ochre, ivory, black. Woodgrain texture, 
clean thick outlines, calm and educational layout.
```

---

## 作品三｜活動封面 📖

**用途：** 書籍或活動手冊封面

```
Ukiyo-e woodblock print style book or event cover. Top-down overhead view 
of three voting items neatly arranged on a tatami mat or dark lacquered 
wooden surface: a voting notification letter (投票通知單), a Taiwan ID card 
(身分證), and a red ink seal/stamp (印章). The composition is centered and 
symmetrical. Intricate traditional Japanese geometric border surrounds the 
entire frame. Chinese brush-stroke title text reads「公民的三寶」at the top. 
Flat bold Ukiyo-e palette: indigo blue, vermillion red, ochre, ivory, black. 
Woodgrain print texture, thick outlines, elegant and formal layout.
```

---

## 製作流程說明

1. **設定 Agent**：在 Antigravity 專案指示裡固定浮世繪風格 prompt，讓每次生成都自動套用一致風格。
2. **下指令方式**：每張圖只描述「構圖與用途」，色彩與風格由系統層級指示控制，不需重複說明。
3. **風格穩定化**：若顏色或線條出現偏差，可在指示補充 `must use woodblock print texture, avoid photorealism, avoid 3D rendering`。
