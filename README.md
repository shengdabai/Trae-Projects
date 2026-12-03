# Trae Projects

[中文](#中文) · [Tests](#tests) · [License](#license)

A collection of small learning and terminal experiments built with [Trae](https://www.trae.ai/). Choose a folder below. This collection does not document a shared installer or hosted demo.

| Entry | What it does and where it stops |
| --- | --- |
| [Gaokao AI Study](Gaokao-AI-Study/README.md) | Extracts text from exam PDFs on your machine. [AI_TUTOR.md](Gaokao-AI-Study/AI_TUTOR.md) is a prompt you can pass to a chat client manually. The extractor does not do OCR, grade work, or contact a model. |
| [Chinese learning app](zh-learning-app/) | Local web app for English-to-Chinese translation, pinyin and segments. [server.js](zh-learning-app/server.js) serves the browser UI in [public/index.html](zh-learning-app/public/index.html). It does not upload sentences to a translation API. |
| [Terminal chat prototype](Claude%20Code/claudecc.js) | A small text chat loop for Kimi or GLM, not the official Claude Code CLI. Separate legacy Python clients are [kimi_chat.py](Claude%20Code/kimi_chat.py) and [glm_chat.py](Claude%20Code/glm_chat.py). |
| [Router wrappers](bin/) | [bin/claude](bin/claude) invokes the third-party [Claude Code Router](https://github.com/musistudio/claude-code-router) via `npx`; [bin/kimi](bin/kimi) configures it for Kimi. They are optional and may install or run an external package. |
| [Third-party skill references](claude%20skillsmp/) | Twelve Git links point to third-party revisions. This branch has no `.gitmodules`, so cloning this repository does not retrieve their contents. Do not treat this directory as a skill installer. Upstream terms apply to upstream material. |

## Run the Chinese learning app

Use a recent Node.js release (the checks here ran on Node.js 24). From a checkout:

```sh
cd zh-learning-app
npm ci
npm start
```

Open <http://127.0.0.1:3000/>. `GET /health` checks the server without loading models. Open the UI and enter a sample sentence, or send `POST /api/translate` with JSON such as `{"english":"Hello world","granularity":"word"}`. Use `char` for character granularity. The app does not need an API key, but the first valid translation can download both direction models through Transformers.js. Later translation can run locally when both models are already cached. Dependency installation also needs network access when packages are not cached. The server binds to loopback and is not a production deployment.

## Extract a PDF or try terminal chat

For Gaokao AI Study, use a Python virtual environment and install [the pinned dependency](Gaokao-AI-Study/requirements.txt) from the `Gaokao-AI-Study/` directory with `python3 -m pip install -r requirements.txt`. Add a PDF you may use to `knowledge_base/papers/` and run `python3 src/ingest_papers.py`. It writes text to `knowledge_base/processed_text/` and skips existing output files. Image-only scans are not transcribed. Sharing extracted text or the tutor prompt with a chat provider is a separate step.

The Node terminal prototype runs from the repository root with `node "Claude Code/claudecc.js" --provider=kimi` or `--provider=glm`. Set only the corresponding `MOONSHOT_API_KEY` or `ZHIPUAI_API_KEY` in your shell. It sends conversation history and system instructions to the chosen API. It also reads `CLAUDE_SKILLS_FILE`, or `AGENTS.md` in the current directory when that variable is unset, and includes that text in the system prompt. Use public or synthetic instructions and test text. Do not commit keys or send private files or learner records.

## Tests

- In `zh-learning-app/` after installing dependencies, run `npm test`. Tests cover local network binding, invalid HTTP input, model-loader retries with stubs, browser error handling with a simulated DOM, and router argument handling with a stub. They do not download models or contact a provider.
- From the repository root, run `python3 -m unittest discover -s tests -v` for the credential-reporting checks. The fixture suite does not use real keys or local account configuration.
- For a PDF smoke test, run the extractor in a temporary copy containing one synthetic text PDF. Check the output text, then rerun and confirm the existing output is unchanged.
- [Repository Hygiene](.github/workflows/repository-hygiene.yml) checks repository guardrails. It does not replace the tool-specific checks above or verify live providers, the browser interface or model output quality.

## 中文

这个仓库包含几个独立工具，不需要整仓安装。中文学习网页按上面的步骤启动，在本机运行翻译、注音和分词。第一次实际翻译可能联网下载两个方向的模型，健康检查不会触发下载。高考工具只从 PDF 提取文本，不做 OCR，也不会自动把试卷交给模型。终端实验与本地网页不同，会把输入、会话历史和所读指令发给配置的模型服务商。请只用有权使用的资料和合成样例。

各工具入口见上表。第三方技能目录只有 Git 提交引用，当前仓库没有可用的子模块地址配置。真实密钥、个人资料及学生材料不要放进提交、日志、公开 Issue 或截图。

## Credits

Built with [Trae](https://www.trae.ai/), maintained by [Tony Sheng](https://github.com/shengdabai). Related projects include [Everything Claude Code](https://github.com/shengdabai/everything-claude-code), [Gaokao Study Materials](https://github.com/shengdabai/gaokao-study-materials), and [Chinese Learning App](https://github.com/shengdabai/chinese-learning-app).

## License

This repository's [MIT License](LICENSE) does not replace notices or licenses on third-party material. For reporting security issues, see [SECURITY.md](SECURITY.md).
