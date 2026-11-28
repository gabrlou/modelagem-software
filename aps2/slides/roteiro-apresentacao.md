# Roteiro de Apresentação (APS2, slides v4)

Site de Loja de Eletrônicos (E-commerce) · Grupo 4 · Modelagem de Software (UFG/INF)

**Meta: 10min15.** Os tempos são estimativas: ensaiem com cronômetro. Os números de slide são os do rodapé (os slides 2 e 14, em tela cheia, e as capas de seção não mostram o número). Páginas e tabelas são as do documento.

| Quem | Slides | Tempo | Termina em |
|---|---|---|---|
| Carlos | 1 a 4 | 2min05 | 2:05 |
| Gabriel | 5 a 8 | 1min55 | 4:05 |
| Kayque | 9 a 13 | 1min55 | 6:05 |
| Luiz | 14 a 16 | 1min50 | 8:00 |
| Yury | 17 a 20 e encerramento | 2min15 | 10:15 |

Cada troca de pessoa conta 5 segundos.

**Regra de ouro:** não leiam os passos na tela. Em cada caso de uso, digam só a ideia em destaque abaixo.

## Carlos (2min05)

| Slide | Tempo | Falar |
|---|---|---|
| 1 Visão geral | 40s | O que a loja faz, o que ficou dentro e fora. "O login só é exigido ao finalizar, e há um único administrador." |
| 2 Diagrama completo | 20s | "Azul é principal, amarelo é apoio. O retângulo é a fronteira do sistema." |
| 3 Atores | 30s | Três usuários e três sistemas externos. O Cliente herda do Visitante. |
| 4 Decisões | 35s | Destacar três: herança, Autenticar como «include», Cancelar como «extend». |

Estudar: 1 (p. 3 e 4), 2.1 (p. 4 e 5), 2.2 (p. 5 e 6), Tabela 1.

## Gabriel (1min55)

| Slide | Tempo | Falar |
|---|---|---|
| 5 Relacionamentos | 30s | «include» sempre acontece; «extend» depende da condição. Explicar o sentido das setas. |
| 6 CU-01 e CU-02 | 25s | O visitante navega e monta o carrinho sem conta. "Os 13 casos seguem este modelo de especificação." |
| 7 CU-03 | 35s | Só existe pedido com login, frete e pagamento: três «include». |
| 8 CU-04 e CU-05 | 25s | O cliente só vê os próprios pedidos; o administrador cuida de produtos e estoque. |

Estudar: 2.3 (p. 6 e 7), CU-01 a CU-05 (p. 7 a 10), Tabelas 2 a 8.

## Kayque (1min55)

| Slide | Tempo | Falar |
|---|---|---|
| 9 CU-06 | 20s | Cada mudança de status avisa o cliente. "Enviado" exige rastreio. |
| 10 CU-07 e CU-08 | 25s | As duas extensões. Só cancela antes do envio; se já pagou, há estorno. |
| 11 CU-09 e CU-10 | 25s | O login é reutilizado por quatro casos; o frete vem de um serviço externo. |
| 12 CU-11 | 25s | A loja não guarda cartão. Pix e boleto aguardam confirmação. |
| 13 CU-12 e CU-13 | 20s | Cadastro transforma visitante em cliente; falha no e-mail não desfaz o status. |

Estudar: CU-06 a CU-13 (p. 10 a 14), Tabelas 9 a 16.

## Luiz (1min50)

| Slide | Tempo | Falar |
|---|---|---|
| 14 Diagrama geral | 20s | Citar os cinco pacotes pelas cores. "Círculo fornece, meio-círculo requer." |
| 15 Percurso | 50s | Seguir os números de 1 a 5, com o dedo no diagrama. |
| 16 Decisões | 40s | Destacar três: API como entrada única, adaptadores e webhook. |

Estudar: 3, 3.1, 3.2 e 3.3 (p. 14 a 18), Tabelas 17 a 19.

## Yury (2min15)

| Slide | Tempo | Falar |
|---|---|---|
| 17 Frontend | 40s | Telas independentes; só a Comunicação com a API requer `IApi`. |
| 18 Backend | 45s | Três camadas; as portas da borda são as mesmas do diagrama geral. |
| 19 Ferramenta, símbolos e o que foi entregue | 15s | Diagramas no draw.io, em UML 2.5; símbolos nas Tabelas 22 e 23; entregamos o PDF e os quatro arquivos `.drawio`. |
| 20 Dois diagramas, a mesma história | 25s | "Os casos de uso dizem o que o sistema faz; os componentes, onde isso acontece. Cada caso de uso tem seu lugar na arquitetura." |
| Obrigado | 10s | Agradecer e abrir para perguntas. |

Estudar: 3.4 e 3.5 (p. 18 a 21), Cap. 4 (p. 21 e 22), Tabelas 20 a 23. Para perguntas sobre requisitos: Apêndices A e B (p. 23 a 25).

## Se atrasar

- Passou de 4:30 quando o Kayque começa: ele resume os slides 9 e 13 em uma frase cada.
- Passou de 6:30 quando o Luiz começa: ele pula o slide 16.
- Passou de 8:30 quando o Yury começa: ele resume o Frontend e o Backend em uma frase cada, pula o 19 e vai à conclusão (20).

## Reserva (depois do "Obrigado!", só para perguntas)

Na ordem: premissas · como ler casos de uso · quatro relacionamentos · status do pedido · cinco pacotes · como ler componentes · dicionário (Backend e Integrações) · dependências · Frontend e Backend em tela cheia.
