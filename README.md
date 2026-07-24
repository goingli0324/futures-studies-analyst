# futures-studies-analyst(未來學研究方法分析器)

A Claude skill that turns raw qualitative and trend data into rigorous futures-studies analysis, organized around Inayatullah's **Six Pillars** framework (mapping, anticipation, timing, deepening, creating alternatives, transforming).

把 Delphi 專家意見、訪談逐字稿、焦點座談紀錄、新聞/政策/產業趨勢資料,轉成結構化、方法論可追溯的未來學分析。涵蓋的方法:

- **Delphi 法** — 專家意見回收的收斂/分歧分析
- **CLA 因果層次分析** — 表層/系統/世界觀/神話隱喻四層挖掘,含四象限地圖與 CLA 內建情境矩陣
- **情境規劃 Scenario Planning** — 五種情境建構法
- **趨勢分析與環境掃描**(STEEP)、**未來三角與未來景緻**、**未來輪**、**浮現議題分析**
- **拆解重組法、回推分析(Backcasting)、超越法、Three Horizons、Cross-Impact Analysis**

定位是「分析引擎」而非「論文寫手」:輸出結構化分析報告(資料概述、方法選擇理由、分析本體、侷限與待驗證事項),可直接作為論文分析章節的素材。適用於學位論文、政策分析、產業前瞻。

## Contents

- `SKILL.md` — 方法選擇邏輯、六大支柱定位、輸出格式
- `references/` — 各方法的操作文件(six_pillars_overview、cla_analysis、delphi_analysis、scenario_planning、trend_environmental_scanning、futures_triangle_landscape、additional_methods、post_2008_updates)

## Install

### Claude Code

```
git clone https://github.com/goingli0324/futures-studies-analyst.git ~/.claude/skills/futures-studies-analyst
```

或透過 marketplace:`/plugin marketplace add goingli0324/muzi-going-skills`

### Claude app / claude.ai

Zip the folder as `futures-studies-analyst.skill` and upload it in **Settings → Skills**.

## License

MIT — see [LICENSE](LICENSE).
