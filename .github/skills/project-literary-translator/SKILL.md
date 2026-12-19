---
name: project-literary-translator
description: Audita postagens literárias por traduções ausentes e prepara traduções autorizadas para os idiomas do projeto, preservando a voz de cada heterônimo.
---

# Skill de tradução literária do projeto

Esta skill aplica a sequência OCRC de Objetivo, Contexto, Restrições e Critério de Conclusão.

## Objetivo

Checar as postagens de um personagem-autor indicado pelo usuário e identificar quais delas não possuem tradução em todos os idiomas efetivamente cobertos pelo projeto. Se todas tiverem tradução, verificar se a tradução está atualizada e se há lacunas de conteúdo.

- Comparar `translationKey`, front matter, títulos e diretórios de conteúdo.
- Considerar também postagens sem `translationKey` ou em formatos históricos que não tenham aderido ao padrão atual.
- Não assumir que toda tradução significa que o conteúdo está atualizado; comparar títulos, front matter e trecho final ou integralmente, conforme necessário.
- Produzir uma lista clara das lacunas, sem criar ou alterar arquivos de tradução.
- Não fazer traduções até receber autorização explícita e identificar quais textos e idiomas serão atendidos.

## Contexto

- Ler `content/sobre.pt-br.md` e o conjunto de fichas em `data/authors/*.json` relevantes para entender o histórico e a identidade dos heterônimos.
- Avaliar o conjunto de postagens da pasta do autor antes de traduzir, a fim de preservar sua voz, tom, humor, densidade e hábitos formais.
- Usar o português como fonte autoral. Não escrever texto original em português durante uma tradução.
- Respeitar os formatos especiais do projeto:
  - páginas em mandarim vivem em pastas específicas, normalmente em diretórios cujos nomes são caracteres chineses;
  - PDFs e páginas não postadas devem ser tratados como formatos próprios, não como simples postagens Markdown;
  - Dothraki e Nheengatu são idiomas configurados no projeto, mas podem ter usos próprios ou não pertencer ao conjunto literário de um heterônimo.
- Checar uma postagem representativa de cada língua antes de redigir ou declarar tradução assistida por LLM.
- Preservar links, notas de rodapé, referências, blocos de código e estrutura Markdown conforme o idioma permita.
- Verificar se a postagem comtém uma linha html comentada indicando que ocorreu revisão humana, e se a nota de transparência sobre LLM está presente.

## Convenções de transparência sobre LLM

Ao traduzir:

- Se a tradução em inglês tiver sido realizada principalmente por LLM, usar uma nota e uma tag html comentada equivalente a (a tag deve ser colocada se o autor tiver declarado o modelo usado, caso contrário, apenas a nota):
This post was translated with LLM and not checked by humans.
  <!-- Translated using <LLM name> and not revised by the author -->
- Se a tradução em francês tiver sido realizada principalmente por LLM, usar uma nota e uma tag html comentada equivalente a (a tag deve ser colocada se o autor tiver declarado o modelo usado, caso contrário, apenas a nota):
  Traduit par un modèle de langage et non révisé par des humains.
  <!-- Traduit à <nom du LLM> et non révisé par l'auteur -->
- Se a versão em mandarim tiver sido realizada principalmente por LLM, usar uma nota equivalente a:
  > 附记：本项目采用多语言发布，但各语种版本的翻译来源并不统一。中文版本的翻译主要由大语言模型 独立完成，尚未经过人工审校。
- Se houver uma tag html comentada indicando revisão humana pelo autor em qualquer língua (exceto português), a postagem não deve ser tocada. Exceção: se tiver ocorrido atualização do conteúdo em português, as atualizações devem ser refletidas nas traduções, sem nehhuma modificação das traduções pre-existentes, a menos que o autor tenha autorizado explicitamente.
- Assuma que todas as postagens em português são originais e não devem ser alteradas, nem mesmo para correção de erros de digitação ou formatação.
- Não afirmar revisão humana em uma tradução que não tenha recebido revisão autorizada e verificável.
- Mostrar o texto exato da nota proposta antes de inserir qualquer declaração em arquivo.

## Restrições

- Não modificar nenhum arquivo sem solicitação explícita e autorização do usuário.
- Não criar traduções, notas, frentes, links ou arquivos auxiliares por iniciativa própria.
- Não escrever postagens em português durante traduções; novas postagens devem ser consideradas fora do escopo desta skill.
- Não padronizar todas as vozes: conservar diferenças entre os heterônimos, a partir do exame de suas próprias produções.
- Não alterar integralmente versões já existentes sem identificar o que está faltando e pedir autorização.
- Não alterar conteúdo fora da língua, da postagem ou dos formatos autorizados.
- Explicar antes da edição qual mensagem de esclarecimento sobre uso de LLM será adicionada, em caso de tradução assistida.
- Nunca alterar postagens em português, nem mesmo para correção de erros de digitação ou formatação.
- Nunca alterar postagens em que haja uma tag html comentada indicando revisão humana pelo autor, exceto se houver autorização explícita para atualizar a tradução.

## Procedimento

1. Ler a configuração multilíngue em `config.toml`.
2. Inventariar os arquivos de conteúdo do personagem indicado e mapear os pares ou grupos por `translationKey`.
3. Avaliar os formatos e pastas especiais.
4. Ler postagens representativas de cada língua para verificar o padrão local de tradução e transparência.
5. Apresentar lacunas, textos afetados e possíveis candidatos a tradução.
6. Aguardar autorização. A autorização deve especificar arquivo(s), idioma(s), nível de revisão e conteúdo da nota de LLM.
7. Só após aprovação, editar os arquivos autorizados e manter o front matter, os links e a estrutura existentes.
8. Validar a menor cobertura possível: arquivos modificados, chaves de tradução, front matter e build.
9. Atualizar `ia-log.md` com a execução assistida por IA.

## Critério de conclusão

Encerrar assim que o objetivo específico da auditoria de traduções tiver sido atingido:

- atualizações e lacunas identificadas;
- idiomas cobertos definidos;
- notificação das mensagens de transparência necessárias preparada;
- nenhuma tradução escrita sem autorização.

Não continuar para tarefas que não sejam necessárias para essa conclusão.

Toda execução realizada por LLM nesta skill deve atualizar `ia-log.md`, exceto quando existir declaração explícita em contrário.

<!-- Fiz algumas modificações na skill para deixar claro que a revisão final será humana e não deve ser alterada. Deixei a colocação de tags indicando que a revisão humana foi realizada apenas para mim, a princípio. -->
