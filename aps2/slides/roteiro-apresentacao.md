# Roteiro de Apresentação (APS2, slides v4)

Site de Loja de Eletrônicos (E-commerce) · Grupo 4 · Modelagem de Software (UFG/INF)

**Meta: 10min35.** Os tempos são estimativas: ensaiem com cronômetro. Os números de slide são os do rodapé (os slides 2, 15, 19 e 21, em tela cheia, e as capas de seção não mostram o número, mas contam na sequência). Páginas e tabelas são as do documento.

| Quem | Slides | Tempo | Termina em |
|---|---|---|---|
| Carlos | 1 a 5 | 2min15 | 2:15 |
| Gabriel | 6 a 9 | 2min | 4:15 |
| Kayque | 10 a 14 | 1min55 | 6:10 |
| Luiz | 15 a 18 | 2min | 8:10 |
| Yury | 19 a 24 e encerramento | 2min25 | 10:35 |

Cada troca de pessoa (5 segundos) está dentro do tempo de quem entra.

**Regra de ouro:** não leiam os passos na tela. Em cada caso de uso, digam só a ideia em destaque abaixo.

**Frase obrigatória (Gabriel, no slide 7, ao abrir o primeiro caso de uso):** "Nos próximos slides, cada caso de uso aparece ampliado a partir da Figura 1 do documento. A miniatura no canto mostra de onde vem o trecho. O asterisco marca um caso que tem outros relacionamentos na Figura 1, e a frase embaixo diz quais." Se o professor perguntar por que não está no documento: "é a mesma Figura 1, só ampliada; nenhum relacionamento foi acrescentado."


## Carlos (2min15)

| Slide | Tempo | Falar |
|---|---|---|
| 1 Visão geral | 40s | O que a loja faz, o que ficou dentro e fora. "O login só é exigido ao finalizar, e há um único administrador." |
| 2 Diagrama completo | 15s | Mostrar o diagrama inteiro: "13 casos de uso, 3 atores à esquerda e 3 sistemas externos à direita." |
| 3 Como ler | 25s | Fronteira, ator, caso de uso, associação e nota. "Azul é principal, amarelo é apoio." |
| 4 Atores | 25s | Três usuários e três sistemas externos. O Cliente herda do Visitante. |
| 5 Decisões | 30s | Destacar três: herança, Autenticar como «include», Cancelar como «extend». |

Estudar: 1 (p. 3 e 4), 2.1 (p. 4 e 5), 2.2 (p. 5 e 6), Tabela 1.

## Gabriel (2min)

| Slide | Tempo | Falar |
|---|---|---|
| 6 Relacionamentos | 30s | «include» sempre acontece; «extend» depende da condição. Explicar o sentido das setas. |
| 7 CU-01 e CU-02 | 30s | Dizer a frase obrigatória acima (5s). O visitante navega e monta o carrinho sem conta. "Os 13 casos seguem este modelo de especificação." |
| 8 CU-03 | 35s | Só existe pedido com login, frete e pagamento: três «include». |
| 9 CU-04 e CU-05 | 25s | O cliente só vê os próprios pedidos; o administrador cuida de produtos e estoque. |

Estudar: 2.3 (p. 6 e 7), CU-01 a CU-05 (p. 7 a 10), Tabelas 2 a 8.

## Kayque (1min55)

| Slide | Tempo | Falar |
|---|---|---|
| 10 CU-06 | 20s | Cada mudança de status avisa o cliente. "Enviado" exige rastreio. |
| 11 CU-07 e CU-08 | 25s | As duas extensões. Só cancela antes do envio; se já pagou, há estorno. |
| 12 CU-09 e CU-10 | 25s | O login é reutilizado por quatro casos; o frete vem de um serviço externo. |
| 13 CU-11 | 25s | A loja não guarda cartão. Pix e boleto aguardam confirmação. |
| 14 CU-12 e CU-13 | 20s | Cadastro transforma visitante em cliente; falha no e-mail não desfaz o status. |

Estudar: CU-06 a CU-13 (p. 10 a 14), Tabelas 9 a 16.

## Luiz (2min)

| Slide | Tempo | Falar |
|---|---|---|
| 15 Diagrama geral | 15s | Citar os cinco pacotes pelas cores. |
| 16 Como ler | 20s | "Círculo fornece, meio-círculo requer. O quadrado na borda é uma porta." |
| 17 Percurso | 45s | Seguir os números de 1 a 5, com o dedo no diagrama. |
| 18 Decisões | 40s | Destacar três: API como entrada única, adaptadores e webhook. |

Estudar: 3, 3.1, 3.2 e 3.3 (p. 14 a 18), Tabelas 17 a 19.

## Yury (2min25)

| Slide | Tempo | Falar |
|---|---|---|
| 19 Frontend (diagrama) | 10s | Mostrar o detalhe: "duas aplicações, cada uma com suas telas." |
| 20 Frontend (explicação) | 30s | Telas independentes; só a Comunicação com a API requer `IApi`. |
| 21 Backend (diagrama) | 10s | Mostrar o detalhe: "três camadas e as portas da borda." |
| 22 Backend (explicação) | 35s | API, módulos e acesso a dados; as portas são as mesmas do diagrama geral. |
| 23 Ferramenta, símbolos e o que foi entregue | 15s | Diagramas no draw.io, em UML 2.5; símbolos nas Tabelas 22 e 23; entregamos o PDF e os quatro arquivos `.drawio`. |
| 24 Dois diagramas, a mesma história | 25s | "Os casos de uso dizem o que o sistema faz; os componentes, onde isso acontece. Cada caso de uso tem seu lugar na arquitetura." |
| Obrigado | 10s | Agradecer e abrir para perguntas. |

Estudar: 3.4 e 3.5 (p. 18 a 21), Cap. 4 (p. 21 e 22), Tabelas 20 a 23. Para perguntas sobre requisitos: Apêndices A e B (p. 23 a 25).

## Se atrasar

- Passou de 4:30 quando o Kayque começa: ele resume os slides 10 e 14 em uma frase cada.
- Passou de 6:30 quando o Luiz começa: ele pula o slide 18.
- Passou de 8:30 quando o Yury começa: ele resume o Frontend e o Backend em uma frase cada pula o 23 e vai à conclusão (24).

## Reserva (depois do "Obrigado!", só para perguntas)

Na ordem: premissas · quatro relacionamentos · status do pedido · cinco pacotes · dicionário (Backend e Integrações) · dependências.
