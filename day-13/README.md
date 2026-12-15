# Day 13: Project: known cases + the demo page

What I built: ...

What it printed: ...

What I learned: ...

![output](output_day13.png)

> How: open Day 13 in your ByteClass classroom and do its 5 steps, all in the browser. Fill the 3 lines above. Upload your screenshot as output_day13.png (that exact name) so the picture line shows it.

---
<details><summary>Only if you use a laptop with Git (not needed in the browser)</summary>

## Learn
- 8 cases a senior checked
- docs/index.html for GitHub Pages
- Procfile + render.yaml for a free Node.js host

## Steps
1. Open your repo folder. Laptop: open Git Bash (Windows) or Terminal (Mac / Linux) and run `cd cbc-internship-web-l3` then `git pull`. Colab: in a cell run `!git clone https://github.com/<your-username>/cbc-internship-web-l3.git` (first time only), then `%cd cbc-internship-web-l3` and `!git pull`; in Colab put `!` before every command below.
2. Make the folder: `mkdir -p day-13` (it is fine if it is already there).
3. Make the file `day-13/evaluate.js`: in VS Code press File > New File, paste the whole Script above, press Ctrl + S (Mac: Cmd + S) and save it as `day-13/evaluate.js`. Colab: start a new cell with the line `%%writefile day-13/evaluate.js`, paste the script under it and run the cell.
4. Run it from the repo folder: `node day-13/evaluate.js`. Colab: `!node day-13/evaluate.js`.
5. Read what it prints. No red error? Good. Take a screenshot of the output (Windows: Win + Shift + S, Mac: Cmd + Shift + 4) and save it as `output_day13.png`.
6. Open your Level 3 repo in VS Code (or Codespaces) and pull the latest files (`git pull`).
7. When you run it, it writes project/EVAL.md, docs/index.html, Procfile and render.yaml.
8. Finish `day-13/README.md`: 3 short lines (what you built, what it printed, one thing you learned) plus your answers to the steps above. Save the screenshot in the same folder as `output_day13.png` and add the line `![output](output_day13.png)`.
9. Save it on GitHub: `git add .` then `git commit -m "Day 13: Project: known cases + the demo page"` then `git push`. (No Git on this computer? On your repo page press Add file > Upload files, drop the files into the right folder and press Commit changes.)
10. Open https://github.com/<your-username>/cbc-internship-web-l3/tree/main/day-13 and check your files are there. Copy that address, paste it in the Day 13 box below and press Send. Day 14 opens at once.
11. Stuck? `ModuleNotFoundError` = run `pip install -r requirements.txt`. `python: command not found` = use `python3`. `No such file or directory` / `FileNotFoundError` = you are not in the repo folder: run `cd cbc-internship-web-l3` first. Still stuck: ask in the class Q&A with a screenshot.

## Task
Check 8 known cases and build the your practice shop demo page.

## Run
```
node day-13/evaluate.js
```

Put your work in this folder, push, and send the folder link in ByteClass.

</details>
