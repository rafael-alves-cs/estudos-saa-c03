# Estudos SAA-C03

Plataforma pessoal de estudos para a certificação **AWS Certified Solutions Architect – Associate (SAA-C03)**.

É uma página só (`index.html`), sem servidor, sem build e sem dependências. Funciona aberta direto do disco ou publicada no GitHub Pages.

## O que ela tem

- **Dashboard:** índice de prontidão (diz se já dá para marcar a prova), horas da semana, sequência de estudo, mapa de dias estudados, domínios da prova e simulados.
- **Evolução:** histórico semana a semana do índice, das horas acumuladas comparadas ao plano e do acerto por domínio, mais os marcos alcançados.
- **Cronograma:** semana de largada e mais 18 semanas, com tópicos, sessões para marcar, feriados e materiais de cada semana.
- **Horas de estudo:** registro de sessões (AWS e outros estudos) com cronômetro, editável direto na tabela.
- **Praticar:** 41 questões originais por domínio, com explicações e modo cronometrado.
- **Simulados** e **caderno de erros.**
- **Materiais:** só conteúdo em português ou com dublagem automática, organizado por semana.
- **Configurações:** data de início, data da prova, horas por dia, rotina da semana, tema (automático, claro ou escuro) e backup.

## Como usar

- **Pelo link:** `https://SEU-USUARIO.github.io/NOME-DO-REPO/`
- **Sem internet:** baixe o `index.html` e abra no navegador.

## Seus dados

- **Os dados ficam só no navegador** da máquina em que você usa (no `localStorage`). Nada é enviado para o GitHub nem para nenhum servidor.
- **Em outra máquina, a plataforma começa do zero.** Para levar o progresso, vá em *Configurações → Exportar backup* e, na outra máquina, em *Importar backup*.
- **Limpar os dados do navegador apaga o progresso daquela máquina.** Exporte o backup de vez em quando.
- O link do Pages e o arquivo aberto do disco guardam dados separados, mesmo na mesma máquina.
- **Não faça commit dos backups.** O `.gitignore` já ignora os arquivos `backup-*.json`.

## Como atualizar

Edite o `index.html` e faça commit. O GitHub Pages publica a nova versão em cerca de um minuto, e os dados salvos no navegador continuam lá.

Onde mexer no código, dentro do `<script>`:

| O que | Constante |
|---|---|
| Semanas, tópicos e materiais de cada semana | `W` |
| Catálogo de materiais | `MAT` |
| Banco de questões | `Q` |
| Feriados | `HOL` |
| Pesos do índice de prontidão | função `readiness` |

## Publicar no GitHub Pages

1. Em *Settings → Pages*, escolha *Deploy from a branch*.
2. Selecione a branch `main`, pasta `/ (root)`, e salve.
3. O link aparece na mesma página em cerca de um minuto.
