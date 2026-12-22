<div align="center">
<img src="docs/banner.svg" alt="Swampify" width="100%">

<a href="https://jonnyrnr.github.io/https-ai.studio-apps-drive-1fodu3epcjJWiQbwrZOGaDNstc5d7yXze/"><img alt="demo live" src="https://img.shields.io/badge/demo-live-3fb950?style=for-the-badge&logo=githubpages&logoColor=fff"></a>
<a href="https://github.com/jonnyrnr/https-ai.studio-apps-drive-1fodu3epcjJWiQbwrZOGaDNstc5d7yXze/actions"><img alt="deploy" src="https://img.shields.io/github/actions/workflow/status/jonnyrnr/https-ai.studio-apps-drive-1fodu3epcjJWiQbwrZOGaDNstc5d7yXze/pages.yml?style=for-the-badge&label=build"></a>
<a href="LICENSE"><img alt="license MIT" src="https://img.shields.io/badge/license-MIT-22c55e?style=for-the-badge"></a>

<img alt="C++" src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=fff">
<img alt="JUCE" src="https://img.shields.io/badge/JUCE-8DC63F?style=flat-square&logo=juce&logoColor=000">
<img alt="CMake" src="https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=fff">
<img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=fff">
<img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=fff">

### A cross-platform JUCE desktop app that puts theHarvester and Sherlock OSINT tools behind one clean GUI.

**[▶ Open the live app](https://jonnyrnr.github.io/https-ai.studio-apps-drive-1fodu3epcjJWiQbwrZOGaDNstc5d7yXze/)** · project page

</div>

> Suggested repository name: **`swampify`** (the current name is an auto-generated AI Studio URL). Use only for lawful, authorised research.

## ✨ Features

- **Native JUCE GUI** (C++17), cross-platform desktop
- **theHarvester**: emails, subdomains, IPs and URLs from public sources
- **Sherlock**: find a username across 300+ sites
- **Safe input**: allow-list sanitising (letters, digits, `.`, `-`, `_`) blocks shell and option injection
- Python tools run from an isolated venv; build, deploy and Docker scripts included

## 🧠 How it works

```mermaid
flowchart LR
  UI[MainComponent<br/>JUCE GUI] --> M[OSINTManager<br/>allow-list sanitiser]
  M -- venv/bin/python --> H[scripts/harvester_wrapper.py<br/>theHarvester]
  M -- venv/bin/python --> S[scripts/sherlock_wrapper.py<br/>Sherlock]
  H & S --> UI
```

```text
src/Main.cpp            app entry
src/MainComponent.*     GUI
src/OSINTManager.*      Python bridge + input sanitising
scripts/                wrappers for theHarvester / Sherlock
build.sh · deploy.sh · deploy-docker.sh · Dockerfile
```

## 🚀 Run it

```bash
git clone https://github.com/jonnyrnr/https-ai.studio-apps-drive-1fodu3epcjJWiQbwrZOGaDNstc5d7yXze.git swampify && cd swampify
./build.sh                # CMake + JUCE 7.0.11 (fetched automatically) + Python venv
# or
cmake -B build -DCMAKE_BUILD_TYPE=Release && cmake --build build
```
Prereqs: CMake 3.21+, a C++17 compiler, Python 3.8+. See [DEPLOYMENT.md](DEPLOYMENT.md) for packaging and Docker.

**Status:** all C++ sources compile against JUCE 7.0.11 headers; a full link/run is not yet verified.

## 🗺️ Roadmap

- [ ] Run scans on a background thread (UI blocks today)
- [ ] Update default theHarvester sources
- [ ] Export results to CSV/JSON
- [ ] Rename repo to `swampify`

## 📄 License

MIT © Jonathan Wiese ([@jonnyrnr](https://github.com/jonnyrnr)). See [LICENSE](LICENSE).
