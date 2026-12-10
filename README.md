# School Clinic Demo

A local, single-file web app that helps a school nurse manage daily clinic work — built with the help of AI, for a non-technical user, from her own paper registers.

**Live demo:** open `index.html` in any browser. All sample data is fictional. Everything runs locally in the browser (localStorage); no server, no account, no data ever leaves the computer.

## Why this exists

School nurses in China keep many paper registers: clinic visits, fever cases, vomiting cases, infectious diseases, class isolation, morning/noon health checks, physical exams, student medical insurance, health education, training records, and medicine stock. When fever or vomiting cases cluster in one class, local CDC rules require fast detection and reporting — hard to spot by flipping through paper.

This tool digitizes those registers column-for-column, so the workflow feels familiar, and adds automatic cluster detection on top.

## Features

- **13 modules** matching the paper registers: dashboard, clinic visits, fever log, vomiting log, infectious diseases, class isolation, morning/noon checks, eye-exercise checks, physical exams & health archives, student insurance, health education, training records, medicine inventory
- **Automatic cluster alerts** based on local CDC rules:
  - Fever: 4 cases in one class within 3 days = yellow warning, 5+ = red outbreak
  - Vomiting / acute gastroenteritis: 2 cases = yellow, 3 = red
  - Extra monitors: single-day spikes, 30% of a class, school-wide influenza-like illness counts
- **Outbreak tracking**: once a class outbreak starts, the whole class block is highlighted until the nurse manually marks it closed
- **Return-to-school rules** built in: fever +48h after recovery, vomiting +72h after symptoms end
- **Privacy first**: student health data stays on the nurse's own PC. The app is one HTML file; records live in browser localStorage, with export/import backup
- **Fictional seed data** included so anyone can try it immediately, clearable in one click

## Tech

- Single HTML file, vanilla JavaScript, no build step, no dependencies
- Designed and iterated through conversation with an AI assistant: the nurse supplied photos of her paper register headers, described the rules in plain language, and reviewed each revision

## 中文说明

校医工作系统演示版：一个本地单文件网页应用，把校医的纸质登记本（接诊、发热、呕吐、传染病、班级隔离、晨午检、体检、医保、健康宣教、培训、药品等）搬到电脑上，并按疾控规则自动监测班级聚集疫情。所有示例数据均为虚构，数据只存在本机浏览器里，不上传任何服务器。
