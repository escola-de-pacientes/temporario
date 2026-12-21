# Prompts de atas da EPDF

Família de quatro prompts para produzir as atas de reunião da Escola de Pacientes DF (EPDF).
Cada prompt funciona sozinho: abra o arquivo, copie o texto inteiro e cole no Claude (ou em outra IA) junto com o material da reunião.

## ⭐ Prompt principal: v4.1

**[`v4.1-ata-nucleo-celular-PRINCIPAL.txt`](v4.1-ata-nucleo-celular-PRINCIPAL.txt) é o prompt principal e o mais importante.**
Ele foi feito a partir da versão enviada por Estêvão Cubas Rolim, diretor da EPDF, e é o que deve ser usado em todos os checkpoints e reuniões registrados no Núcleo EP.

As versões v1, v2 e v3 continuam válidas, cada uma para um momento específico (veja a tabela abaixo).

## Qual prompt usar

| Versão | Arquivo | Quando usar | O que entrega |
|---|---|---|---|
| **v4.1 ⭐** | [`v4.1-ata-nucleo-celular-PRINCIPAL.txt`](v4.1-ata-nucleo-celular-PRINCIPAL.txt) | **Checkpoints e reuniões registradas no Núcleo EP** (uso principal) | Pacote de texto para colar no Núcleo + resumo em PDF para celular |
| v1 | [`v1-ata-word.txt`](v1-ata-word.txt) | Só a ata completa, sem resumo | Ata em Word (.docx) |
| v2 | [`v2-resumo-celular.txt`](v2-resumo-celular.txt) | A ata já existe; falta o resumo para celular | Resumo em PDF para celular |
| v3 | [`v3-ata-word-celular.txt`](v3-ata-word-celular.txt) | Reuniões fora do Núcleo ou com parceiros externos que precisam de documento formal | Ata em Word + resumo em PDF para celular |

## Regra rápida

- **Tem checkpoint no Núcleo EP? Use a v4.1.** Vale também para reunião com parceiro registrada no Núcleo.
- Reunião **fora do Núcleo** que precisa de documento formal: **v3**.
- Só a ata em Word: **v1**.
- A ata já existe e falta o resumo para celular: **v2**.

## Observações

- Os textos dos prompts estão exatamente como foram aprovados pelo grupo. Qualquer alteração deve gerar uma nova versão.
- As duas paletas (ata em verde-azulado, resumo para celular em verde-petróleo) são diferentes de propósito.
- Os prompts pedem que dados de pacientes, CPF, contatos pessoais e informações restritas sejam ocultados. Não cole esses dados no repositório.

## Histórico de versões do prompt principal

- **v4.1** (20/12/2026): revisão sugerida pelo diretor. Projeto obrigatório nos encaminhamentos de reunião do grupo; limite de 300 caracteres conferido no «com apoio de»; escolha do projeto antes de clicar em Adicionar, no roteiro de colagem. Substitui a v4, que continua disponível no histórico do repositório.
- **v4**: primeira versão do prompt principal.
