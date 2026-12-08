# Contributing

[Português](#como-contribuir)

Thank you for helping. This guide covers the TonhoStudios repositories that have no guide of their own. For Spark itself, see [SparkBrowser](https://github.com/BadTonho/SparkBrowser).

## Before you start

- **Spark bugs** go to [SparkBrowser](https://github.com/BadTonho/SparkBrowser/issues), not here.
- **Security problems** never go in a public issue: see the [security policy](https://github.com/TonhoStudios/.github/blob/main/SECURITY.md).
- For anything larger than a small fix, open an issue first so we can agree on the change.

## Pull requests

- Only maintainers can push to these repositories. Fork the repository, make your change on a branch and open a pull request; a maintainer reviews and merges it.
- Keep each pull request to one change, and explain why it is needed.
- **spark-filters:** change `rules/*.json` only, and run `scripts/check-rules.sh` on it. The check also runs on your pull request. Say where the ad or the broken page can be seen (address and what you did). Never edit `published/`: it is signed by the workflow after merging.
- **spark-tools:** changes to a build script must keep the result free of GPL and non-free code, and keep checking the signature of every source.
- Documentation is written in English with a Portuguese (`pt-BR`) translation; please keep both in sync, or say in the pull request that the translation is missing.
- Never commit keys, tokens, passwords or other secrets.

By contributing, you agree that your contribution is licensed under the repository's license (Apache 2.0 unless the repository says otherwise).

---

# Como contribuir

Obrigado por ajudar. Este guia vale para os repositórios da TonhoStudios que não têm guia próprio. Para o próprio Spark, veja o [SparkBrowser](https://github.com/BadTonho/SparkBrowser).

## Antes de começar

- **Bugs do Spark** vão para o [SparkBrowser](https://github.com/BadTonho/SparkBrowser/issues), não aqui.
- **Problemas de segurança** nunca vão numa issue pública: veja a [política de segurança](https://github.com/TonhoStudios/.github/blob/main/SECURITY.md).
- Para algo maior que uma correção pequena, abra uma issue antes para combinarmos a mudança.

## Pull requests

- Só os mantenedores podem fazer push nestes repositórios. Faça um fork, faça a mudança num branch e abra um pull request; um mantenedor revisa e faz o merge.
- Mantenha cada pull request com uma mudança só, e explique por que ela é necessária.
- **spark-filters:** mude só `rules/*.json` e rode o `scripts/check-rules.sh` nele. A verificação também roda no seu pull request. Diga onde o anúncio ou a página quebrada aparece (endereço e o que você fez). Nunca edite `published/`: ele é assinado pelo workflow depois do merge.
- **spark-tools:** mudanças num script de compilação precisam manter o resultado sem código GPL ou não livre, e continuar conferindo a assinatura de todo código-fonte.
- A documentação é escrita em inglês com tradução para português (`pt-BR`); mantenha as duas em sincronia, ou diga no pull request que a tradução está faltando.
- Nunca faça commit de chaves, tokens, senhas ou outros segredos.

Ao contribuir, você concorda que a sua contribuição fica sob a licença do repositório (Apache 2.0, a não ser que o repositório diga outra).
