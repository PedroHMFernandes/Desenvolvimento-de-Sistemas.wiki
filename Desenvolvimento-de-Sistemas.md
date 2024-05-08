# Proposta de software
Pedro Henrique Mansano Fernandes; RA: 10388037; E-mail: pedrovosvisk10@gmail.com

Guilherme Soares Santos; RA: 10417694; E-mail: davidpan20040106@gmail.com

David Pan; RA: 10417694; E-mail: 42303885@mackenzista.com.br

Luana Xin Yi Wu; RA: 10418571; E-mail: luanawu1201@gmail.com

## Plataforma de compra de ingressos online

### 1. O problema ou oportunidade percebida:

Mesmo com a existência de plataformas de venda de ingressos online já consolidadas e disseminadas, ainda há oportunidades significativas para melhorias e inovações nesse mercado. A oportunidade percebida reside na possibilidade de oferecer uma experiência mais personalizada, conveniente e diferenciada para os usuários, superando as limitações e os pontos fracos das plataformas existentes. Isso pode incluir a introdução de novos recursos tecnológicos, aprimoramento da usabilidade, aumento da transparência nos preços e **taxas**. Essa oportunidade é impulsionada pela demanda contínua dos consumidores por entretenimento e eventos culturais, aliada ao avanço tecnológico e à crescente digitalização de diversos setores da sociedade.

### 2. A razão ou justificativa para esta demanda:

A demanda surge da necessidade de tornar o processo de compra de ingressos mais conveniente, rápido e transparente para os consumidores. Com a perene demanda por eventos culturais, esportivos e de entretenimento, há uma oportunidade significativa para uma plataforma online que simplifique e melhore a experiência de compra de ingressos.

### 3. Descrição sucinta do produto de software que será produzido:

O produto será uma plataforma de compra de ingressos online, que permitirá aos usuários buscar eventos por categoria, data e localização, visualizar informações detalhadas sobre os eventos, incluindo preços e disponibilidade de ingressos, selecionar assentos específicos, efetuar o pagamento de forma segura e receber os ingressos em formato digital ou formato físico(se aplicável).

### 4. Identificação dos clientes, usuários e demais envolvidos/impactados com o produto:

Os clientes diretos são os promotores de eventos e as empresas de entretenimento que desejam vender ingressos online. Os usuários finais são os consumidores que procuram comprar ingressos para os eventos. Além disso, outras partes interessadas incluem empresas de cartão de crédito para processamento de pagamentos, empresas de segurança cibernética para garantir a segurança das transações e fornecedores de serviços de entrega de ingressos.

### 5. Identificação dos principais critérios de qualidade para o produto:

Usabilidade: A interface do usuário deve ser intuitiva e fácil de usar, facilitando a busca e a compra de ingressos.
Confiabilidade: O sistema deve ser confiável, garantindo que os ingressos estejam disponíveis para compra quando anunciados e que os pagamentos sejam processados corretamente.
Segurança: Deve-se garantir a segurança das transações financeiras e dos dados pessoais dos usuários.
Disponibilidade: O sistema deve estar disponível 24 horas por dia, 7 dias por semana, para que os usuários possam comprar ingressos a qualquer momento.
Desempenho: A plataforma deve ser capaz de lidar com picos de tráfego durante períodos de vendas concorridas, sem comprometer a velocidade ou a qualidade do serviço.

### 6. Avaliação dos riscos:

Não entrega: Existe o risco de não conseguir entregar os ingressos aos compradores a tempo do evento, o que pode resultar em insatisfação do cliente e danos à reputação da plataforma.
Falhas técnicas: Problemas técnicos, como falhas no sistema de pagamento ou interrupções no site, podem prejudicar a experiência do usuário e afetar a confiança na plataforma.
Desenvolvimento: Atrasos no desenvolvimento do software podem resultar em lançamento tardio no mercado, permitindo que concorrentes ganhem vantagem. Também há o risco de exceder o orçamento previsto para o projeto.

***
## Diagrama do Caso de Uso
![diagrama_de_caso_de_uso](https://github.com/PedroHMFernandes/Desenvolvimento-de-Sistemas/assets/134298800/4277e7ad-9e48-4df3-a938-932d464f3906)

## Especificação do Caso de Uso
**Identificador:** UC01

**Nome:** Compra de Ingressos Online

**Ator Primário:** Usuário (Cliente)

**Sumário:** O sistema deve fornecer as informações necessárias para que o cliente 
consiga comprar o ingresso.

**Pré-condição:**
1. O usuário está logado em sua conta ou realiza o cadastro na plataforma.
2. O usuário deve ter acesso à internet.

**Pós-condição:**
1. Os ingressos adquiridos estão disponíveis para acesso conforme as instruções 
fornecidas pelo sistema, assim como a nota fiscal.

**Fluxo Principal:**
1. O usuário navega pela plataforma para explorar os eventos disponíveis.
2. O usuário utiliza filtros de busca para refinar sua pesquisa por categoria, data, 
localização ou tipo de evento.
3. O sistema exibe uma lista de eventos correspondentes aos critérios de busca 
do usuário.
4. O usuário seleciona um evento de interesse para visualizar mais detalhes.
5. O sistema verifica a disponibilidade de ingressos.
6. O sistema exibe informações detalhadas sobre o evento, incluindo data, hora, 
localização, tipos de ingressos disponíveis e preço.
7. O usuário seleciona o tipo de ingresso desejado e a quantidade.
8. O sistema exibe um resumo do pedido, incluindo o total a ser pago e as opções 
de entrega de ingressos.
9. O usuário confirma o pedido e seleciona o método de pagamento.
10. O sistema redireciona o usuário para uma página segura de pagamento, onde 
ele insere os detalhes do cartão de crédito ou seleciona um método de 
pagamento alternativo.
11. O sistema processa o pagamento de e confirma a compra.
12. O usuário recebe uma confirmação do pedido por e-mail e pela da plataforma.
13. O ingresso do evento é enviado para o usuário, seja de forma física ou digital.

**Fluxo Alternativo 1: O usuário foi redirecionado para a página de um evento 
através de outros sites ou hiperlinks.**
1. O sistema solicita o login ou cadastro caso o usuário não esteja logado.
2. O sistema vai para o passo 5 do fluxo principal.

**Fluxo Alternativo 2: O evento possuí cadeiras e setores.**
1. O sistema verifica a disponibilidade dos setores e cadeiras e exibe para o 
usuário.
2. O usuário seleciona o setor(es) e a(s) cadeira(s).
3. O sistema volta para o passo 8.

[EspecificaçãodoCasodeUso.pdf](https://github.com/PedroHMFernandes/Desenvolvimento-de-Sistemas/files/14828405/EspecificacaodoCasodeUso.pdf)

## Diagrama de Classes
![image](https://github.com/PedroHMFernandes/Desenvolvimento-de-Sistemas/assets/134298800/c825ef98-fd12-441c-ad2e-e561de980961)

## Diagrama de Sequência
![image](https://github.com/PedroHMFernandes/Desenvolvimento-de-Sistemas/assets/134298800/ca51cc2a-21f9-41dc-8ed6-71b51cd23e1a)

## Diagrama de Atividade
![image](https://github.com/PedroHMFernandes/Desenvolvimento-de-Sistemas/assets/134298800/be00b465-145f-4f49-8b24-3a1de4093db4)

## Diagrama de Transição de Estados
![image](https://github.com/PedroHMFernandes/Desenvolvimento-de-Sistemas/assets/134298800/56af68a4-4e08-4627-8413-bd114b8303d9)
