# Estudos SAA-C03

Plataforma pessoal de estudos para a certificação **AWS Certified Solutions Architect – Associate (SAA-C03)**.

É uma página só (`index.html`), sem servidor, sem build e sem dependências. Funciona aberta direto do disco ou publicada no GitHub Pages.

## O que ela tem

- **Dashboard:**
  - faixa com o índice de prontidão, que diz se já dá para marcar a prova;
  - registro de estudo com cronômetro;
  - sessão do dia;
  - cards de totais: dias até a prova, horas, questões, simulados e sequência;
  - horas por semana, domínios, dias de estudo e simulados.
- **Cronograma:**
  - visão por semanas e por mês;
  - semana de largada, 7 semanas de conteúdo (dois temas por semana), 3 de prática e a semana da prova;
  - lab da semana, com o lembrete do que apagar no fim.
- **Horas de estudo:** sessões editáveis direto na tabela.
- **Praticar:** 41 questões originais por domínio, com explicações.
- **Simulados:**
  - registro dos simulados externos;
  - meta de questões e de simulados completos;
  - simulados refeitos contam como questões, mas ficam fora da média.
- **Caderno de erros**, **Evolução** e **Materiais:** só conteúdo em português ou com dublagem automática.
- **Configurações:**
  - data de início e data da prova;
  - horas de cada dia da semana (zero é folga);
  - folga nos feriados;
  - férias: dias de folga que pausam o plano quando pegam a semana inteira de estudo;
  - metas, tema e backup.

## Seus dados

- **Os dados ficam só no navegador** da máquina em que você usa (no `localStorage`). Nada vai para o GitHub nem para nenhum servidor.
- **Em outra máquina, a plataforma começa do zero.** Para levar o progresso, use *Configurações → Exportar backup* e, na outra máquina, *Importar backup*.
- **Limpar os dados do navegador apaga o progresso daquela máquina.** Exporte o backup de vez em quando.
- **Não faça commit dos backups.** O `.gitignore` já ignora os arquivos `backup-*.json`.

## Como atualizar

Edite o `index.html` e faça commit. O GitHub Pages publica a nova versão em cerca de um minuto, e os dados salvos continuam no navegador.

Todo o conteúdo da certificação fica num bloco no início do `<script>`:

| O que | Constante |
|---|---|
| Domínios e pesos da prova | `DOM` |
| Catálogo de materiais | `MAT` |
| Semanas, temas, roteiro das sessões, labs e materiais de cada semana | `W` |
| Feriados | `HOL` |
| Banco de questões | `Q` |

Para outra certificação no futuro, o caminho é criar um bloco desses para ela.

## Publicar no GitHub Pages

1. Em *Settings → Pages*, escolha *Deploy from a branch*.
2. Selecione a branch `main`, pasta `/ (root)`, e salve.
3. O link aparece em cerca de um minuto: `https://SEU-USUARIO.github.io/NOME-DO-REPO/`.
