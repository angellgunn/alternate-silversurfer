---
author: "agunn"
title: "Novidades destes útimos dias"
date: 2026-12-20T11:00:00-03:00
keywords: 
params:
  math: true
translationKey: "dossie"
---

Umas anotações rápidas, mais para deixar um registro que eu mesma possa usar depois. Algumas novidades que deram certo, quase sem problemas, e que ajudam na manutenção e escrita destes repositórios. Lembrando: estou mantendo o repo do Github que criei em julho deste ano, mas também o antigo repo do Bitbucket, quase igual ao novo, mas agora já acumulando algumas diferenças.

**Primeira:** assinaturas _ssh_. Desde o início deste projeto já sabia da existência de assinaturas de _commits_ do [Git][git] com chaves GPG, uma vez que euzinha já havia até [postado][quarta] sobre isso (aquela história de terror, lembram, já tem quase 10 anos, o tempo voa!). Porém, eu nunca tinha me dado ao trabalho de fazer uma assinatura. A gente só comitava com _ssh_ (ou até _https_ quando usava o Ruindows - foi mal, turma de Albuquerque!). Usar criptografia é legal desde que você não precise pensar que ela existe, e esse definitivamente não é o caso do GPG. Esse [GNU Privacy Guard][gnu] é uma implementação do padrão de criptografia [OpenPGP][opgp], que por sua vez foi criado a partir do software [PGP][pgp], que foi criado em 1991, no alvorecer da internet, para proteger conteúdo que as pessoas queriam trocar entre si sem que os olhos de todo mundo pudessem espiar. Para fofoca, sejamos claras, e depois, lógico, para a coisa institucionalizada, a espionagem. Uma idéia muito brilhante do [Philip Zimmerman][zim], que escreveu um programinha de 15k linhas em C em 1991 e quase foi preso por isso, escapando porque ele e a galera do MIT gravaram o programa num livro, de papel mesmo (Doom na batata não foi a idéia mais original).

Ah, mas usar o PGP, ou sua versão _open source_, _openPGP_, ou sua implementação mais famosa, o GPG, é trabalhoso, apesar de nem ser complicado. Eu confesso que sou preguiçosa, herdei do meu pai que é matemático. Para minha felicidade e de toda a torcida do Coríntias, o [OpenSSH][ssh] incluiu, em 2019, a funcionalidade de gerar assinaturas com o comando:
``` ssh-keygen -Y sign ```.
E nos 5 anos seguintes o Git e repositórios de nuvem, como Github, adotaram assinaturas com ssh. Fáceis, seguras, sem quase nenhuma manutenção, é só alegria! Chegamos em 2026 e o Bitbucket também já adotou o padrão. Então, para configurar, tive que fazer algumas coisas. Em primeiro lugar, usar o email do perfil do Github e Bitbucket para identificar o commit no Git. No meu caso, coloquei os meus dados no _config_ do repo do Github e os do Baldolino no Bitbucket (a conta de lá é dele). No Github, autor e _comitter_ tem que ser o mesmo. Já no Bitbucket é possível cadastrar um alias. Se você cadastrar apenas o ```author.email```, o ```committer.email``` usa o mesmo.

``` bash
# Define o Autor (como aparece no histórico de autoria)
git config --local author.name "Nome do Autor"
git config --local author.email "email-alias@exemplo.com"

# Define o Committer (quem assina o commit)
git config --local committer.name "Seu Nome do Perfil"
git config --local committer.email "seu-email-perfil-nuvem@exemplo.com"
 ```

Se não tiver um par de assinaturas (privada e pública) ssh, crie:

```bash
ssh-keygen -t ed25519 -C "seu-email@exemplo.com"
```

Configurar o Git (eu configuro local, mas pode ser feito global), e deixar a assinatura de _commits_ e _tags_ automática (pode deixar manual):

```bash
git config --local gpg.format ssh
git config --local user.signingkey ~/.ssh/id_ed25519.pub

git config --local commit.gpgsign true
git config --local tag.gpgsign true
```

Vá nas configurações de _ssh_ do Github ou Bitbucket (ou Gitlab) e cole o conteúdo de ```cat ~/.ssh/id_ed25519.pub``` (ou seja qual for o nome de sua chave pública).

Configurar o seu IDE favorito também é fácil, se for o caso.

**Segunda:** fórmulas matemáticas no Hugo. Isso é uma complicação, pois esse gerador de páginas estáticas não dá suporte nativo para notação matemática usando markup [LaTex][lat]. E o Baldolino me veio com essa agora de querer colocar formalismo matemático nos textos. A [documentação][doc] do Hugo traz duas soluções recomendadas. A implementação mais direta é a extensão _passthrough_ Goldmark, permitindo que o LaTex seja preservado dentro de _snippets_ de texto para ser renderizado com as engines JavaScript [MathJax][math] ou [KaTex][kat].

Para o setup, configurei a extensão no config.toml:

```toml
[markup]
    [markup.goldmark.extensions.passthrough]
      enable = true
      [markup.goldmark.extensions.passthrough.delimiters]
        block = [['$$', '$$']]
        inline = [['\(', '\)']]

[params]
math = false
```

Mantendo ```math = false```, eu deixo o controle sobre a extensão na própria página.

Criei um _template_ nos _partials_ para carregar a _engine_ Mathjax (math.html):

```html
{{ if .Param "math" }}
<script>
  window.MathJax = {
    tex: {
      inlineMath: [['\\(', '\\)']],
      displayMath: [['$$', '$$']]
    },
    loader: { load: ['ui/safe'] }
  };
</script>
<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@4.1.3/tex-mml-chtml.js"></script>
{{ end }}
```

Fiz com a ajuda da Copilot (modelo GPT 6 Luna), porém o modelo ainda errou a configuração, deixando os delimitadores diferentes entre o config.toml e math.html, e tive que consertar. Meninas, nunca deixem tudo na mão das IA, sempre confiram seu código!
Como nesse projeto não temos um baseof.html, coloquei a chamada do math.html no footer_scripts.html:

```html
{{ partial "math.html" . }}

```

E o resultado pode ser visto nestas fórmulas abaixo:
$$
\begin{aligned}
KL(\hat{y} || y) &= \sum_{c=1}^{M}\hat{y}_c \log{\frac{\hat{y}_c}{y_c}} \\
JS(\hat{y} || y) &= \frac{1}{2}(KL(y||\frac{y+\hat{y}}{2}) + KL(\hat{y}||\frac{y+\hat{y}}{2}))
\end{aligned}
$$

Sim, usei os exemplos da documentação do Hugo, pois tem tudo a ver com o meu trabalho!

**Terceira:** espelhamento inteligente para os repositórios. Até esse momento, eu estava simplesmente fazendo alterações no repo do Github (algellgunn/alternate-silversurfer) e passando manualmente para o Bitbucket. Um espelhamento simples é obviamente impossível, pois foram feitas modificações para desidentificar o repo. Algo mais complexo (e mais arriscado) como usar _branchs_ diferentes e ficar fazendo _pull requests_ vai contra minha cultura pessoal, já sabem. Porém, o Gemini me deu uma sugestão muito bem vinda.

Acrescentei o repo local do Github como _remote_ no repo local do Bitbucket, tendo o cuidado de desabilitar o push:

```bash
git remote add github /caminho/local/do/repo-github
git config remote.github.pushurl no_push

```

Quando altero o repo do Github, vou lá no repo do Bitbucket, faço um _fetch_ e _cherry-pick_ sem comitar (não esqueça do ```-n```!) e resolvo o restante no IDE.

```bash
git fetch github
git cherry-pick -n <hash-do-commit>
```

E temos um espelhamento com revisão manual dos conflitos no seu IDE favorito.

Então é isso, praticamente presentes de Natal para vocês, meninas dev!

[git]: https://git-scm.com/
[quarta]: /quarta.pt-br.md
[gnu]: https://www.gnupg.org/
[opgp]: https://www.openpgp.org/
[pgp]: https://www.geeksforgeeks.org/computer-networks/pgp-authentication-and-confidentiality/
[zim]: https://en.wikipedia.org/wiki/Phil_Zimmermann
[ssh]: https://www.openssh.org/
[lat]: https://www.latex-project.org/
[doc]: https://gohugo.io/configuration/markup/#passthrough
[math]: https://www.mathjax.org/
[kat]: https://katex.org/
