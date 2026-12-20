# Guia de contribuição

Este guia explica como propor uma mudança neste repositório. Foi escrito para quem **não é programador**: tudo pode ser feito pelo site do GitHub, no navegador.

## A regra principal

**Ninguém altera a branch principal diretamente.** Toda mudança segue três passos:

1. **Branch:** você faz a mudança em uma cópia separada (uma "branch").
2. **Pull request:** você pede que a mudança seja incorporada.
3. **Revisão:** alguém da direção ou da coordenação confere e aprova. Só então a mudança entra na branch principal.

Assim, nada entra sem que outra pessoa tenha visto, e qualquer mudança pode ser desfeita.

## Antes de começar

- Tenha uma conta no GitHub, de preferência ligada ao seu e-mail da UnB.
- Envie o seu nome de usuário à direção e aceite o convite de colaborador (chega por e-mail ou nas notificações do GitHub).

## Como propor uma mudança pelo navegador

**Para editar um arquivo que já existe:**
1. Abra o arquivo no GitHub e clique no ícone de lápis (✏️ *Edit this file*).
2. Faça a alteração.
3. Clique em **Commit changes...**.
4. Escreva uma mensagem curta dizendo o que mudou (veja os exemplos abaixo).
5. Marque **Create a new branch for this commit and start a pull request** e clique em **Propose changes**.
6. Na tela seguinte, revise a descrição e clique em **Create pull request**.

**Para adicionar um arquivo novo:**
1. Abra a pasta onde ele vai ficar e clique em **Add file** > **Upload files** (ou **Create new file**).
2. Siga os passos 3 a 6 acima.

## Como escrever o pull request

No título, diga **o que** muda. Na descrição, diga **por que** e **como conferir**.

Exemplos de títulos:
- "Atualiza prompt v4: inclui campo de link da reunião"
- "Adiciona material do curso, módulo 1"
- "Corrige grafia de nomes no README dos prompts"

## Revisão

- Quem revisa abre a aba **Files changed**, confere as mudanças e, se estiver tudo certo, clica em **Merge pull request** > **Confirm merge**.
- Se algo precisar mudar, quem revisa deixa um comentário no pull request, e quem propôs ajusta na mesma branch.
- Quem propõe a mudança não aprova o próprio pull request.

## Regras específicas deste repositório

- **Prompts de atas** (`prompts-atas/`): os textos são os aprovados pelo grupo. Para mudar um prompt, abra um pull request explicando o motivo e, se a mudança for grande, crie uma nova versão em vez de apagar a antiga. A v4 é a principal.
- **Nomes de arquivos:** use letras minúsculas, sem acentos e com hífens no lugar de espaços (ex.: `v4-ata-nucleo-celular.txt`).
- **Conteúdo de usos anteriores:** o repositório já foi usado antes, em agosto de 2026 (ex.: `NOTION-DESIGN-SYSTEM.md` e a branch atual). Esse conteúdo não deve ser alterado nem apagado até a direção decidir o que fazer com ele.
- **Uso de IA:** mudanças preparadas com IA (Claude, ChatGPT e outras) seguem o mesmo caminho: branch, pull request e revisão humana. A IA não aprova pull requests.

## O que nunca colocar aqui

Este repositório é **público**. Não coloque:
- dados de pacientes ou de participantes de pesquisa;
- CPF, telefone, e-mail pessoal ou endereço;
- senhas, chaves de acesso ou tokens;
- trabalhos ainda não publicados ou informações internas sensíveis.

Se algo assim for enviado por engano, avise a direção imediatamente: apagar o arquivo não basta, porque ele continua no histórico.

## Dúvidas

Fale com a coordenação ou a direção da EPDF antes de abrir o pull request.
