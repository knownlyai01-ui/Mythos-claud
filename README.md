# Mythos-claud

A C++17-first experimental AI application scaffold. This is an independent project and is not affiliated with, endorsed by, or a recreation of Anthropic or its Claude models.

## Status

Early foundation only. This repository does not contain frontier-model weights and does not claim to reproduce Claude. AI responses require an authorized model provider/API and compliance with that provider's terms.

## Build

Requirements: CMake 3.20+ and a C++17 compiler.

```bash
cmake -S . -B build
cmake --build build
./build/mythos
```

On Windows, run the generated `mythos.exe` from the selected build configuration.

## Project principles

- Use documented, authorized APIs and respect provider rate limits.
- Never commit API keys, passwords, access tokens, private keys, or personal data.
- Store secrets in environment variables or local untracked configuration.
- Do not build or use features for unauthorized access, malware, credential theft, stealth, evasion, or disruption.
- Keep security research defensive and within an explicitly authorized scope.
- Respect copyright, licenses, privacy, and applicable law.
- Review AI-generated output; it is not guaranteed correct or safe.

## GitHub policy awareness

Contributors must follow GitHub's current Terms of Service, Acceptable Use Policies, and Community Guidelines. This checklist reduces risk but cannot guarantee that every future change or use complies. Review the current policies before adding features, automation, datasets, or integrations.

- [GitHub Terms of Service](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service)
- [GitHub Acceptable Use Policies](https://docs.github.com/en/site-policy/acceptable-use-policies/github-acceptable-use-policies)
- [GitHub Community Guidelines](https://docs.github.com/en/site-policy/github-terms/github-community-guidelines)
- [Secret scanning overview](https://docs.github.com/en/code-security/secret-scanning/introduction/about-secret-scanning)

## Contributing and security

Read [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md) before submitting changes.

## License

This repository currently contains an MIT License. See [LICENSE](LICENSE).
