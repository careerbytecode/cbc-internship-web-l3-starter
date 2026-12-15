# Day 9: Run a real server

What I built: ...

What it printed: ...

What I learned: ...

![output](output_day9.png)

> How: open Day 9 in your ByteClass classroom and do its 5 steps, all in the browser. Fill the 3 lines above. Upload your screenshot as output_day9.png (that exact name) so the picture line shows it.

---
<details><summary>Only if you use a laptop with Git (not needed in the browser)</summary>

## Learn
- node:http comes with Node.js
- The port comes from PORT (hosts set it)
- Secrets live in the environment, .env.example in Git

## Steps
1. Open your repo folder. Laptop: open Git Bash (Windows) or Terminal (Mac / Linux) and run `cd cbc-internship-web-l3` then `git pull`. Colab: in a cell run `!git clone https://github.com/<your-username>/cbc-internship-web-l3.git` (first time only), then `%cd cbc-internship-web-l3` and `!git pull`; in Colab put `!` before every command below.
2. Make the folder: `mkdir -p app day-09` (it is fine if it is already there).
3. Make the file `app/serve.js`: in VS Code press File > New File, paste the part of the Script above from the line `# ===== app/serve.js =====` down to the next `# =====` line, press Ctrl + S (Mac: Cmd + S) and save it as `app/serve.js`. Colab: start a new cell with the line `%%writefile app/serve.js`, paste the script under it and run the cell.
4. Make the file `day-09/use_serve.js`: in VS Code press File > New File, paste the part of the Script above from the line `# ===== day-09/use_serve.js =====` down to the next `# =====` line, press Ctrl + S (Mac: Cmd + S) and save it as `day-09/use_serve.js`. Colab: start a new cell with the line `%%writefile day-09/use_serve.js`, paste the script under it and run the cell.
5. Run it from the repo folder: `node day-09/use_serve.js`. Colab: `!node day-09/use_serve.js`.
6. Read what it prints. No red error? Good. Take a screenshot of the output (Windows: Win + Shift + S, Mac: Cmd + Shift + 4) and save it as `output_day9.png`.
7. Open your Level 3 repo in VS Code (or Codespaces) and pull the latest files (`git pull`).
8. Run: node day-09/use_serve.js (to keep it running: APP_KEY=cbk_... node app/serve.js and open http://localhost:8000).
9. Finish `day-09/README.md`: 3 short lines (what you built, what it printed, one thing you learned) plus your answers to the steps above. Save the screenshot in the same folder as `output_day9.png` and add the line `![output](output_day9.png)`.
10. Save it on GitHub: `git add .` then `git commit -m "Day 9: Run a real server"` then `git push`. (No Git on this computer? On your repo page press Add file > Upload files, drop the files into the right folder and press Commit changes.)
11. Open https://github.com/<your-username>/cbc-internship-web-l3/tree/main/day-09 and check your files are there. Copy that address, paste it in the Day 9 box below and press Send. Day 10 opens at once.
12. Stuck? `ModuleNotFoundError` = run `pip install -r requirements.txt`. `python: command not found` = use `python3`. `No such file or directory` / `FileNotFoundError` = you are not in the repo folder: run `cd cbc-internship-web-l3` first. Still stuck: ask in the class Q&A with a screenshot.

## Task
Start a real server and call it like a user.

## Run
```
node day-09/use_serve.js
```

Put your work in this folder, push, and send the folder link in ByteClass.

</details>
