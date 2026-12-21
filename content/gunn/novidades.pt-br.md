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

Primeiro: assinaturas _ssh_. Desde o início deste projeto já sabia da existência de assinaturas de _commits_ do [Git][git] com chaves GPG, uma vez que euzinha já havia até [postado][quarta] sobre isso (aquela história de terror, lembram, já tem quase 10 anos, o tempo voa!). Porém, eu nunca tinha me dado ao trabalho de fazer uma assinatura. A gente só comitava com _ssh_ (ou até _https_ quando usava o Ruindows - foi mal, turma de Albuquerque!). Usar criptografia é legal desde que você não precise pensar que ela existe, e esse definitivamente não é o caso do GPG. Esse [GNU Privacy Guard][gnu] é uma implementação do padrão de criptografia [OpenPGP][opgp], que por sua vez foi criado a partir do software [PGP][pgp], que foi criado em 1991, no alvorecer da internet, para proteger conteúdo que as pessoas queriam trocar entre si sem que os olhos de todo mundo pudessem espiar. Para fofoca, sejamos claras, e depois, lógico, para a coisa institucionalizada, a espionagem. Uma idéia muito brilhante do [Philip Zimmerman][zim], que escreveu um programinha de 15k linhas em C em 1991 e quase foi preso por isso, escapando porque ele e a galera do MIT gravaram o programa num livro, de papel mesmo (Doom na batata não foi a idéia mais original).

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

Segundo: fórmulas matemáticas no Hugo. Isso é uma complicação pois esse gerador de páginas estáticas não dá suporte nativo para notação matemática. E o Baldolino me veio com essa agora de querer colocar formalismo matemático nos textos. 

[git]: https://git-scm.com/
[quarta]: /quarta.pt-br.md
[gnu]: https://www.gnupg.org/
[opgp]: https://www.openpgp.org/
[pgp]: https://www.geeksforgeeks.org/computer-networks/pgp-authentication-and-confidentiality/
[zim]: https://en.wikipedia.org/wiki/Phil_Zimmermann
[ssh]: https://www.openssh.org/
