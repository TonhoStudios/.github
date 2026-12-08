# Security policy

[Português](#política-de-segurança)

This policy covers the repositories of the TonhoStudios organization that have no policy of their own. For Spark itself, see [Spark's security policy](https://github.com/BadTonho/SparkBrowser/security/policy).

## Reporting a vulnerability

**Do not open a public issue, pull request or discussion for a security problem.** Use GitHub's private vulnerability reporting: open the **Security** tab of the affected repository and choose **Report a vulnerability**. The report stays private until a fix is available.

Include what is affected, what an attacker could do, and the steps to reproduce it. Remove personal data, tokens and passwords from anything you attach.

We aim to acknowledge a report within **7 days**. These projects are maintained by volunteers, so this is a goal, not a guarantee. Once fixed, you are credited in the release notes if you wish.

## Scope

Of special interest:

- Anything that could make Spark accept a file not signed by these repositories' keys, or an older one than it already has.
- A program, manifest or rules file published here that does not match its source.
- A workflow that could expose a signing key or publish without it being checked.

Out of scope: websites and ad networks themselves, and rules that only block too much or too little (open a normal issue in [spark-filters](https://github.com/TonhoStudios/spark-filters/issues) instead).

## Good-faith research

We will not take legal action against research that follows this policy: test only your own installation, do not access other people's data or degrade services, and give us reasonable time to fix the problem before disclosing it.

---

# Política de segurança

Esta política vale para os repositórios da organização TonhoStudios que não têm política própria. Para o próprio Spark, veja a [política de segurança do Spark](https://github.com/BadTonho/SparkBrowser/security/policy).

## Relatar uma vulnerabilidade

**Não abra uma issue, pull request ou discussão pública para um problema de segurança.** Use o relato privado de vulnerabilidades do GitHub: abra a aba **Security** do repositório afetado e escolha **Report a vulnerability**. O relato fica privado até haver uma correção.

Inclua o que é afetado, o que um atacante poderia fazer e os passos para reproduzir. Tire dados pessoais, tokens e senhas de qualquer anexo.

A meta é responder a um relato em até **7 dias**. Estes projetos são mantidos por voluntários, então isso é uma meta, não uma garantia. Depois da correção, você recebe o crédito nas notas da versão, se quiser.

## Escopo

De interesse especial:

- Qualquer coisa que faça o Spark aceitar um arquivo não assinado pelas chaves destes repositórios, ou um mais antigo que um que ele já tem.
- Um programa, manifesto ou arquivo de regras publicado aqui que não corresponda ao código-fonte.
- Um workflow que possa expor uma chave de assinatura ou publicar sem que ela seja conferida.

Fora do escopo: os próprios sites e redes de anúncio, e regras que só bloqueiam demais ou de menos (para isso, abra uma issue normal no [spark-filters](https://github.com/TonhoStudios/spark-filters/issues)).

## Pesquisa de boa-fé

Não tomaremos medidas legais contra pesquisas que sigam esta política: teste só na sua própria instalação, não acesse dados de outras pessoas nem prejudique serviços, e dê um prazo razoável para a correção antes de divulgar o problema.
