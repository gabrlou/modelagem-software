# Roteiro de Apresentação (APS2)

Site de Loja de Eletrônicos (E-commerce) · Grupo 4 · Modelagem de Software (UFG/INF)

**Meta: 10:25.** Os tempos são estimativas (cerca de 2,5 palavras por segundo): ensaiem com cronômetro. Os números de slide são os do rodapé; os slides em tela cheia e as capas de seção contam na sequência. Há uma versão com miniaturas dos slides em `roteiro-apresentacao.pdf`.

**Como usar:** em cada slide, a coluna *Dizer* traz o texto sugerido. O que está em **negrito** **não está escrito no slide**: é o que vocês precisam falar. Não leiam o que já está na tela; usem as frases como base e falem com as suas palavras.

| Quem | Slides | Tempo | Termina em |
|---|---|---|---|
| Carlos | 1 a 5 | 2min15 | 2:15 |
| Gabriel | 6 a 9 | 2min00 | 4:15 |
| Kayque | 10 a 14 | 1min55 | 6:10 |
| Luiz | 15 a 18 | 2min00 | 8:10 |
| Yury | 19 a 25 | 2min15 | 10:25 |

Cada troca de pessoa (cerca de 5 segundos) está dentro do tempo de quem entra.

## Carlos: Cap. 1, atores e decisões de modelagem (2min15)

**Slide 1: Visão geral (40s).** *No slide:* O Cliente, os serviços externos, a área administrativa, o que está dentro e fora do escopo.

> “Bom dia, somos o Grupo 4 e vamos apresentar o Site de Loja de Eletrônicos. É uma loja virtual: o cliente navega por um catálogo com filtros de categoria, marca e preço, monta o carrinho e finaliza o pedido. **O pagamento e o frete vêm de serviços externos, e o cliente é avisado por e-mail.** A loja tem uma área administrativa. Ficaram fora cupons, avaliações, troca e devolução, nota fiscal e marketplace. **Duas premissas importantes: o login só é pedido ao finalizar o pedido, e existe um único tipo de administrador.”**

**Slide 2: Diagrama completo (15s).** *No slide:* A Figura 1, sem texto.

> “Este é o diagrama de casos de uso completo: **são 13 casos de uso.** À esquerda ficam os três atores que usam o sistema, e à direita os três sistemas externos. O retângulo é a fronteira do sistema.”

**Slide 3: Como ler (25s).** *No slide:* Os símbolos desenhados: fronteira, ator, caso de uso, associação e nota.

> “Para ler o diagrama: o retângulo é a fronteira, o boneco é um ator, a elipse é um caso de uso e a linha liga o ator ao caso em que ele participa. **A nota guarda a condição de um «extend».** Azul são os 7 casos principais e amarelo os 6 de apoio. A cor só agrupa: o significado está nas formas.”

**Slide 4: Atores (25s).** *No slide:* Principais à esquerda, secundários à direita, e a herança do Cliente.

> “São seis atores. Três usuários: Visitante, Cliente e Administrador. E três sistemas externos: Gateway de Pagamento, Serviço de Frete e Serviço de E-mail. **O Cliente é um Visitante autenticado**, então herda tudo o que o visitante faz e ganha finalizar e consultar pedidos.”

**Slide 5: Decisões de modelagem (30s).** *No slide:* Seis decisões, uma linha cada.

> “Das seis decisões, destaco três. Primeira: o Cliente herda do Visitante, **para os casos de navegação não se repetirem.** Segunda: Autenticar Usuário é um «include»; **é um passo igual para finalizar, consultar e administrar, então fica em um caso só.** Terceira: Filtrar e Cancelar são «extend», **porque o fluxo base funciona sem eles.” Passagem: “Gabriel, pode mostrar os relacionamentos.”**

Estudar: 1 (p. 3 e 4), 2.1 (p. 4 e 5), 2.2 (p. 5 e 6), Tabela 1.

## Gabriel: Relacionamentos e CU-01 a CU-05 (2min00)

**Slide 6: Relacionamentos (30s).** *No slide:* As oito ligações «include» e as duas «extend», com o sentido das setas.

> “O «include» é obrigatório: **o caso de origem sempre executa o de destino**, como Finalizar Pedido, que sempre inclui Autenticar. O «extend» é condicional: **só entra quando a condição da nota acontece**, como filtrar na navegação. **A seta do «include» sai de quem inclui; a do «extend» sai da extensão e aponta para o caso base.** No diagrama são oito «include» e dois «extend».”

**Slide 7: CU-01 e CU-02 (30s).** *No slide:* Visão ampliada da Figura 1, com a miniatura, o asterisco e o fluxo de cada caso.

> “Daqui em diante, cada caso aparece ampliado a partir da Figura 1: **a miniatura mostra de onde vem o trecho, e o asterisco marca relacionamentos que ficaram fora do recorte e estão listados embaixo.** No CU-01, o visitante navega e abre um produto; **o filtro é o CU-07, um «extend».** No CU-02, **o carrinho funciona sem conta.** Todos os 13 casos seguem este modelo: ator, pré-condição, fluxo e alternativos.”

**Slide 8: CU-03 Finalizar Pedido (35s).** *No slide:* Os nove passos do fluxo e os alternativos A1, E1, E2 e E3.

> “O CU-03 é o centro do sistema. O cliente se autentica, informa o endereço, escolhe frete e pagamento e confirma; **o sistema reserva o estoque e cria o pedido.** Ele inclui três casos: autenticar, calcular frete e processar pagamento, **então só existe pedido com os três.** Nos alternativos: **Pix e boleto aguardam a confirmação**, e um pagamento recusado permite tentar outra forma.”

**Slide 9: CU-04 e CU-05 (25s).** *No slide:* Os fluxos dos dois casos.

> “No CU-04, **o cliente só vê os próprios pedidos; se tentar abrir o de outro, o acesso é negado.** **Daí ele pode cancelar, que é o «extend» CU-08.** No CU-05, o administrador cadastra e edita produtos e ajusta o estoque, **que nunca fica negativo.” Passagem: “Kayque, segue.”**

Estudar: 2.3 (p. 6 e 7), CU-01 a CU-05 (p. 7 a 10), Tabelas 2 a 8.

## Kayque: CU-06 a CU-13 (1min55)

**Slide 10: CU-06 Gerenciar Pedidos (20s).** *No slide:* Fluxo do administrador e o CU-13 como «include».

> “No CU-06, o administrador filtra os pedidos e muda o status. **A cada mudança, o cliente é avisado por e-mail, pelo CU-13.** **Para marcar como enviado, é preciso informar o código de rastreio.”**

**Slide 11: CU-07 e CU-08 (25s).** *No slide:* As duas extensões e os alternativos.

> “Aqui estão os dois «extend». Filtrar e buscar só entra quando o visitante usa um filtro. Cancelar pedido **só é possível antes do envio; se o pedido já foi pago, o sistema pede o estorno ao gateway**, e o cliente recebe um e-mail.”

**Slide 12: CU-09 e CU-10 (25s).** *No slide:* O CU-09 incluído por quatro casos; o CU-10 e o Serviço de Frete.

> “Autenticar Usuário é incluído por quatro casos: finalizar, consultar pedidos e as duas telas do administrador. **Se as credenciais estão erradas, a mensagem é genérica, sem dizer qual dado errou.** No frete, o sistema envia CEP, peso e dimensões ao serviço; **se ele estiver fora do ar, a finalização não avança.”**

**Slide 13: CU-11 Processar Pagamento (25s).** *No slide:* O CU-11 e o Gateway de Pagamento.

> “No pagamento, **a loja não guarda dados de cartão: tudo passa pelo gateway.** Pix e boleto não são aprovados na hora; **o pedido fica aguardando o aviso de confirmação.** **Se o prazo expira, o pedido é cancelado e o estoque reservado volta.”**

**Slide 14: CU-12 e CU-13 (20s).** *No slide:* Cadastro e e-mail de status.

> “Cadastrar-se é como o visitante vira cliente; **se o CPF ou o e-mail já existem, o sistema sugere entrar.** O CU-13 envia o e-mail de status; **se o envio falha, ele tenta de novo, mas a mudança de status não é desfeita.” Passagem: “Luiz, agora a arquitetura.”**

Estudar: CU-06 a CU-13 (p. 10 a 14), Tabelas 9 a 16.

## Luiz: Arquitetura: geral, percurso e decisões (2min00)

**Slide 15: Diagrama geral (15s).** *No slide:* A Figura 2, sem texto.

> “Passando para a arquitetura. Este é o diagrama geral, em **cinco pacotes: Frontend em azul, Backend em verde, Integrações em amarelo, Serviços Externos em lilás e Dados em rosa.**”

**Slide 16: Como ler (20s).** *No slide:* Componente, interface fornecida, interface requerida, porta e dependência desenhados.

> “Para ler: **o círculo é uma interface fornecida, o que o componente oferece; o meio-círculo é uma interface requerida, o que ele precisa.** O quadrado na borda é uma porta, e a seta tracejada é uma dependência entre pacotes.”

**Slide 17: Percurso de um pedido (45s).** *No slide:* Cinco marcadores sobre o diagrama e cinco frases curtas.

> “Vamos seguir a finalização do pedido. **Um:** a Interface da Loja chama a API pela interface IApi, na porta HTTPS. **Dois:** a API encaminha ao Pedidos, que usa carrinho e estoque. **Três:** o Pedidos usa os adaptadores de frete e de pagamento, que falam com os serviços externos. **Quatro:** o gateway confirma Pix ou boleto pelo webhook, a interface IConfirmacao, e o adaptador avisa o Pedidos por IPedidos. **Cinco:** as notificações mandam o e-mail e tudo é gravado no banco por IDados.”

**Slide 18: Decisões de arquitetura (40s).** *No slide:* Seis decisões, uma linha cada.

> “Destaco três decisões. **A API é a única entrada, então segurança e perfil ficam em um lugar só.** **Os adaptadores isolam os serviços externos: se trocarmos de gateway, de frete ou de e-mail, muda só o adaptador.** E o retorno do pagamento entra por um webhook; **é a única chamada no sentido contrário, do adaptador para o Pedidos.” Passagem: “Yury, mostre o interior do Frontend e do Backend.”**

Estudar: 3, 3.1, 3.2 e 3.3 (p. 14 a 18), Tabelas 17 a 19.

## Yury: Frontend, Backend e conclusão (2min15)

**Slide 19: Frontend (diagrama) (10s).** *No slide:* A Figura 3, sem texto.

> “Este é o interior do Frontend: **duas aplicações, a loja e o painel administrativo, cada uma com suas telas**, e um componente de comunicação.”

**Slide 20: Frontend (explicação) (30s).** *No slide:* As telas de cada aplicação e a Comunicação com a API em destaque.

> “As telas são independentes, nenhuma chama a outra. **Todas usam o componente Comunicação com a API, que cuida da sessão e das requisições HTTPS** e é o único que requer a IApi. Por isso a seta «usa» sai do bloco de cada aplicação. **O painel tem um login próprio do administrador.”**

**Slide 21: Backend (diagrama) (10s).** *No slide:* A Figura 4, sem texto.

> “E este é o Backend: **três camadas, com as portas da borda no topo e na base.”**

**Slide 22: Backend (explicação) (35s).** *No slide:* Cinco marcadores: camadas, portas do topo e da base.

> “A camada de API tem **dois controladores, o da loja e o administrativo, e a Segurança e Perfis, que valida o perfil antes de cada operação.** Depois vêm os módulos de negócio, que usam as interfaces uns dos outros, e o acesso a dados, com os Repositórios. **As portas são as mesmas do diagrama geral: duas IApi no topo, as saídas IPagamento, IFrete, IEmail e IDados na base, e a entrada IPedidos para o aviso do pagamento.”**

**Slide 23: Ferramenta e entrega (15s).** *No slide:* Draw.io, lista de símbolos, documento e arquivos entregues.

> “Os diagramas estão no draw.io, em UML 2.5, e entregamos o PDF e os quatro arquivos .drawio. **A lista de símbolos está no capítulo 4 do documento, nas Tabelas 22 e 23.”**

**Slide 24: Conclusão (25s).** *No slide:* A síntese: cada caso de uso tem onde acontecer na arquitetura.

> “Resumindo: **os casos de uso dizem o que o sistema faz e para quem; os componentes dizem onde isso acontece.** Cada caso de uso tem o seu lugar na arquitetura, e cada dependência entre componentes tem um motivo registrado no documento.”

**Slide 25: Obrigado (10s).** *No slide:* Encerramento.

> “Obrigado. Ficamos à disposição para as perguntas.”

Estudar: 3.4 e 3.5 (p. 18 a 21), Cap. 4 (p. 21 e 22), Tabelas 20 a 23. Para perguntas sobre requisitos: Apêndices A e B (p. 23 a 25).

## Se atrasar

- Passou de 4:30 quando o Kayque começa: ele resume os slides 10 e 14 em uma frase cada.
- Passou de 6:30 quando o Luiz começa: ele pula o slide 18.
- Passou de 8:30 quando o Yury começa: ele resume o Frontend e o Backend em uma frase cada, pula o 23 e vai à conclusão (24).

## Reserva (depois do “Obrigado!”, só para perguntas)

Se o professor perguntar sobre um desses assuntos, voltem ao slide correspondente. A ordem na apresentação é a da tabela.

| Slide de reserva | O que dizer |
|---|---|
| Premissas | “Foram suposições nossas para fechar lacunas do tema: web app responsivo, login só ao finalizar, um perfil administrativo, pagamento por cartão, Pix ou boleto pelo gateway, e-mail como único canal e cancelamento automático do pedido não pago. Estão no capítulo 1.3 do documento.” |
| Quatro tipos de relacionamento | “Associação liga ator e caso; generalização é a herança do Cliente; «include» é obrigatório e «extend» é condicional. A Tabela 2 do documento mostra cada símbolo.” |
| Status do pedido | “O pedido passa por aguardando pagamento, pago, em separação, enviado e entregue. Pode ser cancelado até o envio; se já foi pago, há estorno e o estoque volta. Cada mudança gera um e-mail, e falha no e-mail não desfaz nada. Está no Apêndice A.” |
| Cinco pacotes | “Frontend, Backend, Integrações, Dados e Serviços Externos. Frontend e Backend têm detalhe interno porque têm um nível que o geral não mostra; os outros são componentes simples ou sistemas de terceiros.” |
| Dicionário: Backend | “A API fornece IApi e usa as interfaces dos módulos; cada módulo fornece a sua. O Banco de Dados fornece IDados, usada só pelos Repositórios. Tabelas 17 e 18.” |
| Dicionário: Integrações | “O Adaptador de Pagamento fornece IPagamento e IConfirmacao e requer IGateway e IPedidos; os de frete e e-mail fornecem IFrete e IEmail. Trocar um serviço externo muda só o adaptador.” |
| Dependências | “Cada seta tem um motivo: por exemplo, o Catálogo usa IEstoque para mostrar a disponibilidade, e o Pedidos usa IPagamento para cobrar. Está resumido na Tabela 19.” |

## Perguntas prováveis

### Gerais

- **Por que 13 casos de uso, se o ideal seria poucos?** São 7 principais e 6 de apoio. Os de apoio (Autenticar, Calcular Frete, Processar Pagamento, Notificar e os dois «extend») são partes reutilizadas pelos principais, e por isso aparecem como «include» e «extend» e com os sistemas externos.
- **Por que Cancelar é «extend» e não um caso próprio?** O cancelamento só começa a partir da consulta de pedidos e só vale se o pedido ainda não foi enviado. O caso base, Consultar Pedidos, funciona sem ele.
- **Por que só dois detalhes internos (Frontend e Backend)?** São os que têm um nível interno que o diagrama geral não mostra. Integrações e Dados são componentes simples, e os Serviços Externos são sistemas de terceiros.
- **Frontend e Backend são pacote ou componente?** No diagrama geral são pacotes, porque agrupam componentes. Nos detalhes são desenhados como componentes, para mostrar as interfaces e as portas da borda.
- **Por que os slides mostram o diagrama ampliado e não a Figura 1 inteira?** É a mesma Figura 1, ampliada; nenhum relacionamento foi acrescentado. A miniatura marca de onde vem o trecho, e o asterisco lista o que ficou fora do recorte.
- **Como os diagramas foram feitos?** No draw.io, em UML 2.5. Os arquivos .drawio estão na entrega. (Respondam o que for verdade para o grupo sobre o uso de ferramentas de apoio.)

### Casos de uso

- **Por que Calcular Frete e Processar Pagamento são casos de uso, se o usuário não os “executa”?** São casos de apoio: partes reutilizadas pelo CU-03, e é neles que os sistemas externos participam. Por isso aparecem como «include», com o Serviço de Frete e o Gateway de Pagamento como atores.
- **Por que Autenticar Usuário é «include» e não «extend»?** Porque é obrigatório: sem login não há finalização, consulta de pedidos nem área administrativa. O «extend» é para fluxo condicional.
- **O Cliente herda do Visitante. Então herda também o Cadastrar-se?** Herda a navegação e o carrinho. O cadastro só faz sentido para quem ainda não tem conta; no diagrama, ele é associado só ao Visitante (CU-12).
- **Por que o Gateway de Pagamento aparece no cancelamento (CU-08)?** Porque, se o pedido já foi pago, o cancelamento pede o estorno ao gateway.
- **O cancelamento automático por prazo é um caso de uso?** Não. É uma regra do pagamento (fluxo E3 do CU-11) e uma premissa, e não tem ator humano.

### Arquitetura

- **O adaptador de pagamento chama o Pedidos? Isso não cria dependência circular?** É a única chamada em sentido contrário: o gateway avisa o adaptador pelo webhook, e o adaptador repassa ao Pedidos por IPedidos. Sem isso, ninguém marcaria o pedido como pago.
- **Se o gateway cair, o que acontece?** O RNF-05 diz que falha em serviço externo não derruba o sistema. No CU-11, o pedido fica aguardando verificação, sem cobrança duplicada.
- **Como trocar de gateway?** Só o adaptador de pagamento muda; os módulos conhecem apenas IPagamento (RNF-06).
- **Que estilo de arquitetura é esse?** Uma aplicação web em camadas, com o Backend dividido em módulos. O documento não usa o nome “monólito modular”, então digam com as suas palavras.
- **O Pedidos requer seis interfaces. Isso não é acoplamento demais?** Ele coordena a finalização do pedido (carrinho, estoque, frete, pagamento e notificação), por isso depende de todos. É uma escolha consciente.

### Requisitos e segurança

- **Como os requisitos não funcionais aparecem nos diagramas?** Em partes: a Segurança e Perfis atende o controle por perfil, a porta HTTPS atende a comunicação segura e os adaptadores atendem a troca de serviços. O documento não traz uma tabela ligando cada RNF a um componente: se perguntarem, admitam isso e expliquem esses três.
- **E se dois clientes tentarem comprar o último item?** O estoque é reservado ao criar o pedido e baixado quando o pagamento é aprovado (RN-04). O tratamento de concorrência não foi detalhado, então a resposta é que isso ficaria para a implementação.

### Escopo

- **Por que não há recuperação de senha, perfil do cliente ou avaliações?** Ficaram fora por escolha, para manter o modelo simples e dentro do tema. O capítulo 1.2 lista o que ficou de fora.

