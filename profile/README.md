<p align="center">
  <img src="https://raw.githubusercontent.com/omc-community/.github/main/avatar.png" width="96" height="96" alt="OMC Community logo">
</p>

<h1 align="center">OMC Community</h1>

<p align="center">
  Community-maintained plugins, integrations, and tools for the Oh-My-CPA and CLIProxyAPI ecosystems.
</p>

---

## About

OMC Community is a community-run space for building and sharing extensions compatible with [Oh-My-CPA](https://github.com/WizisCool/oh-my-cpa) (OMC) and [CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) (CPA). The organization is maintained independently of the core projects; it does not speak for their maintainers.

## Projects

| Repository | Description |
| --- | --- |
| [omc-plugins](https://github.com/omc-community/omc-plugins) | Plugin registry and submission guidelines. |
| [omc-workbuddy-oauth](https://github.com/omc-community/omc-workbuddy-oauth) | WorkBuddy and WorkBuddy AI OAuth integration. |
| [omc-zcode-oauth](https://github.com/omc-community/omc-zcode-oauth) | Z.ai and BigModel OAuth integration. |
| [omc-qoder-oauth](https://github.com/omc-community/omc-qoder-oauth) | Qoder and Qoder CN OAuth integration. |
| [omc-trae-oauth](https://github.com/omc-community/omc-trae-oauth) | Trae and Trae CN OAuth integration. |
| [omc-opencode-zen-free](https://github.com/omc-community/omc-opencode-zen-free) | OpenCode Zen free-model provider integration. |
| [omc-doubaowork-oauth](https://github.com/omc-community/omc-doubaowork-oauth) | Doubao Work OAuth integration. |

The registry also includes plugins contributed by other developers, including `omcpa-codex-candy-eval` by [Yorick-Ryu](https://github.com/Yorick-Ryu) / haowang02. See the registry for the current listings and their respective authors.

## Registry sources

- Combined registry: `https://raw.githubusercontent.com/omc-community/omc-plugins/main/registry.json`
- Community contributions: `https://raw.githubusercontent.com/omc-community/omc-plugins/main/community.json`
- Existing compatibility endpoint: `https://raw.githubusercontent.com/omc-community/omc-plugins/main/official.json`

The `official.json` filename is retained for compatibility with existing configurations; it does not imply that this organization or its plugins are maintained by the core Oh-My-CPA project. CLIProxyAPI users can add these URLs to `plugins.store-sources` in `config.yaml`.

## Contributing

Contributions, bug reports, and suggestions are welcome. See [omc-plugins](https://github.com/omc-community/omc-plugins) for submission guidelines and testing requirements.
