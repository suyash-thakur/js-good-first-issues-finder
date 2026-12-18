# Good First Issues

This is a list of JavaScript repositories with good first issues for newcomers to open source. Contributions are welcome!

This list gets updated every day at midnight.

## [blixtrade/pump-fun-mcp](https://github.com/blixtrade/pump-fun-mcp)

- [Report how many transactions wallet_trades could not read](https://github.com/blixtrade/pump-fun-mcp/issues/9)
- [Replace the machine-specific path in the README Options block](https://github.com/blixtrade/pump-fun-mcp/issues/6)
- [Add --version and read the server version from package.json](https://github.com/blixtrade/pump-fun-mcp/issues/3)

## [blixtrade/pump-fun-tracker](https://github.com/blixtrade/pump-fun-tracker)

- [Document the --json output fields and the NO_COLOR and BLIX_NO_FOOTER variables](https://github.com/blixtrade/pump-fun-tracker/issues/7)
- [Move launch and graduation row formatting into lib/feed.js and test it](https://github.com/blixtrade/pump-fun-tracker/issues/6)
- [Exit with an error on unknown flags instead of ignoring them](https://github.com/blixtrade/pump-fun-tracker/issues/5)
- [Add a --version flag](https://github.com/blixtrade/pump-fun-tracker/issues/3)
- [Reject bad or missing values for --min-dev-buy, --max-dev-buy and --limit](https://github.com/blixtrade/pump-fun-tracker/issues/2)

## [blixtrade/pumpfun-discord-alerts](https://github.com/blixtrade/pumpfun-discord-alerts)

- [Add --dry-run flag to preview alerts in stdout without posting to Discord](https://github.com/blixtrade/pumpfun-discord-alerts/issues/3)
- [Reject unknown positional mode instead of silently falling back to launches](https://github.com/blixtrade/pumpfun-discord-alerts/issues/2)

## [blixtrade/solana-memecoin-screener](https://github.com/blixtrade/solana-memecoin-screener)

- [Make --search match the ticker and the name separately so ^ and $ work](https://github.com/blixtrade/solana-memecoin-screener/issues/14)
- [Stop clean() from cutting emoji in half in long token names and tickers](https://github.com/blixtrade/solana-memecoin-screener/issues/13)
- [Document source differences, --dex matching and the --json row fields](https://github.com/blixtrade/solana-memecoin-screener/issues/10)
- [Show the real match count in the header instead of the --limit count](https://github.com/blixtrade/solana-memecoin-screener/issues/3)

## [blixtrade/memecoin-telegram-bot](https://github.com/blixtrade/memecoin-telegram-bot)

- [Add --version flag to cli.js](https://github.com/blixtrade/memecoin-telegram-bot/issues/3)
- [Gracefully handle empty launches list in /new command](https://github.com/blixtrade/memecoin-telegram-bot/issues/4)
- [Add /curve <mint> and /bundles <mint> commands to reply()](https://github.com/blixtrade/memecoin-telegram-bot/issues/2)

## [blixtrade/memecoin-alert-bot](https://github.com/blixtrade/memecoin-alert-bot)

- [Add a --version flag to alert-bot](https://github.com/blixtrade/memecoin-alert-bot/issues/9)
- [Move the .env loader into lib/ and support `export KEY=value` lines](https://github.com/blixtrade/memecoin-alert-bot/issues/6)
- [Stop retrying Telegram and Discord requests that fail with a 4xx error](https://github.com/blixtrade/memecoin-alert-bot/issues/3)

## [blixtrade/memecoin-paper-trading](https://github.com/blixtrade/memecoin-paper-trading)

- [Validate --slippage instead of silently changing it](https://github.com/blixtrade/memecoin-paper-trading/issues/14)
- [Add a --version flag](https://github.com/blixtrade/memecoin-paper-trading/issues/8)
- [Validate the count in "paper history [n]"](https://github.com/blixtrade/memecoin-paper-trading/issues/2)

## [blixtrade/memecoin-api](https://github.com/blixtrade/memecoin-api)

- [Add createClient({ key, baseUrl, timeoutMs }) helper for bound defaults](https://github.com/blixtrade/memecoin-api/issues/11)
- [Add retryAfter and toJSON() serialization to MemecoinApiError](https://github.com/blixtrade/memecoin-api/issues/12)

## [blixtrade/solana-whale-tracker](https://github.com/blixtrade/solana-whale-tracker)

- [Reject passing both a token mint and --trending at the same time](https://github.com/blixtrade/solana-whale-tracker/issues/20)
- [Bound the seen trade ID set in --watch mode so long runs stay flat in memory](https://github.com/blixtrade/solana-whale-tracker/issues/22)
- [Report refresh failures on stderr in --watch --json mode](https://github.com/blixtrade/solana-whale-tracker/issues/18)

## [d-kavinraja/openbridge](https://github.com/d-kavinraja/openbridge)

- [Clean up /v1/models pagination/aliases and native relay headers/IDs](https://github.com/d-kavinraja/openbridge/issues/29)
- [Implement openbridge doctor diagnostic command](https://github.com/d-kavinraja/openbridge/issues/35)
- [CI/test hygiene: complete syntax check, pin actions, split tests, add coverage](https://github.com/d-kavinraja/openbridge/issues/31)
- [Fix terminal/UI edge cases (narrow box, mixed TTY streams, color depth)](https://github.com/d-kavinraja/openbridge/issues/30)
- [Clean up CLI argument parsing, help, and exit hygiene](https://github.com/d-kavinraja/openbridge/issues/26)

## [blixtrade/solana-wallet-tracker](https://github.com/blixtrade/solana-wallet-tracker)

- [Reject non-numeric --history, --interval and --min-sol values](https://github.com/blixtrade/solana-wallet-tracker/issues/2)
- [Keep tracking the other wallets when one fails during the startup history](https://github.com/blixtrade/solana-wallet-tracker/issues/5)
- [Move wallet-list parsing into lib and test the --file format](https://github.com/blixtrade/solana-wallet-tracker/issues/6)

## [blixtrade/memecoin-mcp-server](https://github.com/blixtrade/memecoin-mcp-server)

- [Reject non-object JSON-RPC payloads locally with -32600 before calling upstream](https://github.com/blixtrade/memecoin-mcp-server/issues/14)
- [Process trailing JSON-RPC message on stdin EOF without a final newline](https://github.com/blixtrade/memecoin-mcp-server/issues/13)

## [blixtrade/solana-rug-checker](https://github.com/blixtrade/solana-rug-checker)

- [Do not count pools or closed accounts as insider holders](https://github.com/blixtrade/solana-rug-checker/issues/6)
- [Remove the trailing separator when the holder count is unknown](https://github.com/blixtrade/solana-rug-checker/issues/5)
- [Add a --version flag](https://github.com/blixtrade/solana-rug-checker/issues/3)
- [Respect --fail-on 0 and reject invalid --fail-on values](https://github.com/blixtrade/solana-rug-checker/issues/2)

## [layer5io/docs](https://github.com/layer5io/docs)

- [[UI] Navbar causes horizontal scroll overflow and search bar input overlaps icons between 900px and 1100px](https://github.com/layer5io/docs/issues/1390)
- [Convert Images into Meshery Design.](https://github.com/layer5io/docs/issues/646)
- [[Bug] Image not rendering correctly](https://github.com/layer5io/docs/issues/1207)
- [[Docs] Convert Static Image to Meshery Design - 4](https://github.com/layer5io/docs/issues/794)
- [[Docs] Convert Static Image to Meshery Design - 3](https://github.com/layer5io/docs/issues/793)
- [Screen capture includes Grammarly](https://github.com/layer5io/docs/issues/543)

## [NotAFlightRisk/android-rom-compat](https://github.com/NotAFlightRisk/android-rom-compat)

- ["Show more" on search drops keyboard focus back to the top](https://github.com/NotAFlightRisk/android-rom-compat/issues/285)
- [The phone list filter needs the exact name, so "samsung s23" finds nothing](https://github.com/NotAFlightRisk/android-rom-compat/issues/284)
- [Search finds nothing when a question has "the", "work" or "5G" in it](https://github.com/NotAFlightRisk/android-rom-compat/issues/283)
- [Search gets ROM names typed as two words wrong, like "lineage os"](https://github.com/NotAFlightRisk/android-rom-compat/issues/282)
- [Sitemap lastmod misses most changes to a page](https://github.com/NotAFlightRisk/android-rom-compat/issues/281)
- [The Docker image doesn't send the same headers as the live site](https://github.com/NotAFlightRisk/android-rom-compat/issues/280)
- [Search links 404 on a plain static host](https://github.com/NotAFlightRisk/android-rom-compat/issues/278)
- [Old compare links and URLs with spaces get no useful suggestions](https://github.com/NotAFlightRisk/android-rom-compat/issues/277)
- [Ten codename links go to the wrong phone](https://github.com/NotAFlightRisk/android-rom-compat/issues/276)

## [AI-WorkDeck/aiworkdeck](https://github.com/AI-WorkDeck/aiworkdeck)

- [GFI: #66 Quick-check runbook for contributors / 编辑器语言 Quick check 操作说明](https://github.com/AI-WorkDeck/aiworkdeck/issues/1081)
- [GFI: Add a bilingual README for hello-evidence-plugin / 证据来源示例插件 README](https://github.com/AI-WorkDeck/aiworkdeck/issues/2020)
- [GFI: Archive one internal doc into docs/dev-notes/ / 归档一篇内部笔记](https://github.com/AI-WorkDeck/aiworkdeck/issues/1079)

## [liberfree-org/liber](https://github.com/liberfree-org/liber)

- [Review the Spanish translation of Pride and Prejudice, chapter 1](https://github.com/liberfree-org/liber/issues/22)
- [Try the books with a screen reader](https://github.com/liberfree-org/liber/issues/34)
- [Read a chapter on your phone and report anything that feels off](https://github.com/liberfree-org/liber/issues/33)
- [Write a book-club guide as a notes extension](https://github.com/liberfree-org/liber/issues/32)
- [Check the story-map pins for Pride and Prejudice](https://github.com/liberfree-org/liber/issues/31)
- [Check the story-map pins for Around the World in Eighty Days](https://github.com/liberfree-org/liber/issues/30)
- [Then and now: add places from chapters 1 to 6 of Eighty Days](https://github.com/liberfree-org/liber/issues/29)
- [Regency words: add notes for chapters 2 to 6](https://github.com/liberfree-org/liber/issues/28)
- [Translate Around the World in Eighty Days, chapter 1, into Spanish](https://github.com/liberfree-org/liber/issues/27)
- [Translate Pride and Prejudice, chapter 1, into German](https://github.com/liberfree-org/liber/issues/26)
- [Translate Pride and Prejudice, chapter 1, into French](https://github.com/liberfree-org/liber/issues/25)

## [nolawi/codegrowth](https://github.com/nolawi/codegrowth)

- [Give dependency counting its own test file, one case per manifest](https://github.com/nolawi/codegrowth/issues/219)
- [Add unit tests for parseSemver and compareSemver](https://github.com/nolawi/codegrowth/issues/218)
- [readme --decline: a broken .codegrowth.json error doesn't name the file](https://github.com/nolawi/codegrowth/issues/217)
- [pyproject.toml: a dependency with extras makes the whole list count as 0](https://github.com/nolawi/codegrowth/issues/216)
- [Cargo dependencies written as [dependencies.name] tables aren't counted](https://github.com/nolawi/codegrowth/issues/215)
- [Add CODE_OF_CONDUCT and a support note](https://github.com/nolawi/codegrowth/issues/59)
- [Find unreferenced files in Go and Rust](https://github.com/nolawi/codegrowth/issues/34)

## [modjolt/modjolt](https://github.com/modjolt/modjolt)

- [Windows: make HTTPie's new --curl command work in PowerShell](https://github.com/modjolt/modjolt/issues/28)
- [Python apps: say it when the sandbox cannot read the app's Python](https://github.com/modjolt/modjolt/issues/27)
- [Translation: the quick start in your language](https://github.com/modjolt/modjolt/issues/24)
- [Add .NET: suggest how to restore, build and test a C# app](https://github.com/modjolt/modjolt/issues/23)
- [Add PHP: suggest how to install and test a Composer app](https://github.com/modjolt/modjolt/issues/22)
- [Windows: try ModJolt in PowerShell and list what breaks (no code)](https://github.com/modjolt/modjolt/issues/20)
- [Windows: run one command in WSL2 and post what it says (no code)](https://github.com/modjolt/modjolt/issues/19)
- [Wanted mod: newest entries first in jrnl](https://github.com/modjolt/modjolt/issues/16)
- [Try a mod on a real Linux machine and tell us how it went (no code)](https://github.com/modjolt/modjolt/issues/15)
- [Try the gravity demo in your browser and tell us how it runs (no code)](https://github.com/modjolt/modjolt/issues/14)
- [Install: warn about the wrong Node.js when the app uses .nvmrc or .node-version](https://github.com/modjolt/modjolt/issues/13)
- [Config: show a command instead of clearing it when no value is given](https://github.com/modjolt/modjolt/issues/11)
- [Wanted mod: xxHash in CyberChef](https://github.com/modjolt/modjolt/issues/6)

## [DahanItamar/DockNest](https://github.com/DahanItamar/DockNest)

- [docs: add an "If an alert does not arrive" section to alerts.md](https://github.com/DahanItamar/DockNest/issues/352)
- [docs: list the Change and Self-heal alert events in alerts.md](https://github.com/DahanItamar/DockNest/issues/409)

## [ReduxISU/Redux_GUI](https://github.com/ReduxISU/Redux_GUI)

- [Add GitHub and YouTube icons to the site footer](https://github.com/ReduxISU/Redux_GUI/issues/448)

## [yolo-hipster/Encyclopedia-Automatica](https://github.com/yolo-hipster/Encyclopedia-Automatica)

- [Write an entry: Hyperparameter](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/309)
- [Write an entry: Recurrent Neural Network](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/307)
- [Write an entry: Cellular automaton](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/305)
- [Write an entry: Loss Function](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/301)
- [Translate Activation function into Français](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/299)
- [Write an entry: Le Chatelier's principle](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/293)
- [Write an entry: Hidden Markov Model](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/279)
- [Build an interactive demo: Large language model](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/269)
- [Build an interactive demo: Graph neural network](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/268)
- [Write an entry: Hallucination](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/267)
- [Write an entry: Gradient Boosting](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/254)
- [Write an entry: Turing machine](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/252)
- [Write an entry: Benford's Law](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/239)
- [Write an entry: Halting problem](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/247)
- [Build an interactive demo: Cross validation](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/244)
- [Write an entry: GPT](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/243)
- [Write an entry: Doppler Effect](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/240)
- [Write an entry: Monty Hall Problem](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/238)
- [Write an entry: Simpson's Paradox](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/237)
- [Translate Chemical equilibrium into Deutsch](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/58)
- [Translate Attention mechanism into 日本語](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/48)
- [Translate Attention mechanism into Italiano](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/47)
- [Build an interactive demo: Rayleigh scattering](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/143)
- [Build an interactive demo: Snells law](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/130)
- [Build an interactive demo: Quantum error correction](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/109)
- [Build an interactive demo: Attention mechanism](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/43)
- [Write an entry: Few-Shot Learning](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/218)
- [Write an entry: Expert System](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/215)
- [Write an entry: Emergent Abilities](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/205)
- [Write an entry: Dropout](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/171)
- [Write an entry: Diffusion Model](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/167)
- [Write an entry: Contrastive Learning](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/37)
- [Write an entry: Context Window](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/36)
- [Write an entry: Constitutional AI](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/35)
- [Write an entry: Clustering](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/34)
- [Build an interactive demo: Data augmentation](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/236)
- [Build an interactive demo: Byte pair encoding](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/235)
- [Write an entry: GAN (Generative Adversarial Network)](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/233)
- [Write an entry: Bayesian Network](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/26)
- [Write an entry: BERT](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/28)
- [Write an entry: Bias-Variance Tradeoff](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/29)
- [Write an entry: Chain-of-Thought Prompting](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/31)
- [Write an entry: Chinese Room](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/32)
- [Write an entry: Classification](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/33)
- [Write an entry: Convolutional Neural Network](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/38)
- [Translate Attention mechanism into Español](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/44)
- [Translate Attention mechanism into Deutsch](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/45)
- [Build an interactive demo: Banach tarski paradox](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/49)
- [Translate Banach tarski paradox into Français](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/50)
- [Translate Banach tarski paradox into Español](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/51)
- [Translate Banach tarski paradox into Deutsch](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/52)
- [Translate Banach tarski paradox into Português](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/53)
- [Translate Banach tarski paradox into Italiano](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/54)
- [Translate Banach tarski paradox into 日本語](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/55)
- [Translate Chemical equilibrium into Français](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/56)
- [Translate Chemical equilibrium into Español](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/57)
- [Build an interactive demo: Richard feynman](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/96)
- [Build an interactive demo: Quantum superposition](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/110)
- [Write an entry: Decision Tree](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/132)
- [Build an interactive demo: Adam optimizer](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/141)
- [Build an interactive demo: Prisoners dilemma](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/142)
- [Write an entry: Deep Learning](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/165)
- [Write an entry: Dimensionality Reduction](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/169)
- [Write an entry: Embedding](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/202)
- [Build an interactive demo: Artificial general intelligence](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/203)
- [Write an entry: Evolutionary Algorithm](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/206)
- [Write an entry: Explainable AI](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/216)
- [Write an entry: Fine-Tuning](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/224)
- [Write an entry: Quantum entanglement](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/164)
- [Write an entry: decoherence](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/162)
- [Write an entry: Hilbert space](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/154)
- [Write an entry: Yoshua Bengio](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/144)
- [Write an entry: Gravitational lensing](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/118)
- [Write an entry: Schelling's segregation model](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/117)
- [Write an entry: Allen Brady](https://github.com/yolo-hipster/Encyclopedia-Automatica/issues/80)

## [jason5ng32/MyIP](https://github.com/jason5ng32/MyIP)

- [Translate the README into your language](https://github.com/jason5ng32/MyIP/issues/415)
- [Service Status: add a status page for a service you rely on](https://github.com/jason5ng32/MyIP/issues/513)
- [Ad & Tracker Blocking Test: add a vendor the test doesn't cover yet](https://github.com/jason5ng32/MyIP/issues/514)
- [Connectivity test: review the country list for where you live](https://github.com/jason5ng32/MyIP/issues/515)
- [🇪🇸 Spanish (es) UI translation](https://github.com/jason5ng32/MyIP/issues/420)
- [Connectivity test: add sites to an existing import list](https://github.com/jason5ng32/MyIP/issues/399)
- [Connectivity test: add a country list for your country](https://github.com/jason5ng32/MyIP/issues/452)

## [sproutboat/sproutd](https://github.com/sproutboat/sproutd)

- [sproutd stats: a live per-app view (memory, requests, wakes)](https://github.com/sproutboat/sproutd/issues/44)
- [An unknown wrangler key makes a compiled app answer app not found](https://github.com/sproutboat/sproutd/issues/24)

## [ITC-cloud-soft/biz-ai](https://github.com/ITC-cloud-soft/biz-ai)

- [docs: 日本語 README for plugins/superagent-source](https://github.com/ITC-cloud-soft/biz-ai/issues/15)
- [docs: 日本語 and 简体中文 README for plugins/completions](https://github.com/ITC-cloud-soft/biz-ai/issues/14)
- [Try pnpm try:chat with your own Slack and tell us where you got stuck](https://github.com/ITC-cloud-soft/biz-ai/issues/12)
- [Try pnpm demo in GitHub Codespaces or a Dev Container and tell us how it went](https://github.com/ITC-cloud-soft/biz-ai/issues/5)
- [ci: run pnpm test and pnpm validate on pull requests (GitHub Actions)](https://github.com/ITC-cloud-soft/biz-ai/issues/4)
- [docs: 日本語の README for examples/leave-requests](https://github.com/ITC-cloud-soft/biz-ai/issues/2)

## [distronode-corporation/mcp-patchbay](https://github.com/distronode-corporation/mcp-patchbay)

- [--help: list the short forms -h, help and -v in the usage text](https://github.com/distronode-corporation/mcp-patchbay/issues/52)
- [README Development section: match CONTRIBUTING on test time and the Node version](https://github.com/distronode-corporation/mcp-patchbay/issues/53)

## [Lennonhaha/fibemate](https://github.com/Lennonhaha/fibemate)

- [test(fml-dsa): cover ACVP sigGen/sigVer through the public API](https://github.com/Lennonhaha/fibemate/issues/296)
- [[Docs] randombytes.h calls itself a stub but is the real OS-backed RNG](https://github.com/Lennonhaha/fibemate/issues/345)
- [build: pin npm, pip and image layers by hash (Pinned-Dependencies 8/10)](https://github.com/Lennonhaha/fibemate/issues/297)
- [docs(doc-index): 更正 #256 的断言（生成器其实存在），并附编码扫描结论](https://github.com/Lennonhaha/fibemate/issues/257)

## [neomjs/devindex](https://github.com/neomjs/devindex)

- [Remove the unused webpack-dev-server devDependency](https://github.com/neomjs/devindex/issues/216)
- [Add Reset filters button and polite row-count status to DevIndex](https://github.com/neomjs/devindex/issues/197)

## [nextcloud/talk-desktop](https://github.com/nextcloud/talk-desktop)

- [Opening and minimizing the APP by clicking the icon in the system tray](https://github.com/nextcloud/talk-desktop/issues/2062)
- [Add language/locale settings](https://github.com/nextcloud/talk-desktop/issues/1034)

## [nextcloud/tables](https://github.com/nextcloud/tables)

- [Autoselect the only dropdown option for required fields](https://github.com/nextcloud/tables/issues/3296)
- [Casesensitive frontend filter for text in selection columns](https://github.com/nextcloud/tables/issues/458)

## [nextcloud/serverinfo](https://github.com/nextcloud/serverinfo)

- [Title: PostgreSQL performance warning: 948,750 dead tuples after upgrading to Nextcloud 35.0.2 (AIO 15.0.2 Beta)](https://github.com/nextcloud/serverinfo/issues/1266)

## [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops)

- [i18n: translate the interview modes (plan/practice/debrief) to Portuguese (Brazil)](https://github.com/career-ops-hq/career-ops/issues/3408)
- [fix(tracker-addition): a score summary bulleted with `•` is not read](https://github.com/career-ops-hq/career-ops/issues/6754)
- [refactor(providers): careerviet and itviec carry the same city lookup twice](https://github.com/career-ops-hq/career-ops/issues/6430)

