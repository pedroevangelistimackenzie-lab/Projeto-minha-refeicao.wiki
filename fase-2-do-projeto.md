<html><head></head><body><h1>Minha Refeição — Modelo de Domínio (Diagrama de Classes)</h1>
<p><strong>Cenário de uso:</strong> Assinar Plano de Refeições
<strong>Método aplicado:</strong> Roteiro "Método de Construção de Diagrama de Classes de Domínio" (Material de Apoio — Semana 08)</p>
<p>Este documento registra as etapas do método aplicadas ao cenário do enunciado (identificação de classes, atributos e associações) e o diagrama final. Publique a imagem do diagrama logo abaixo do título "Diagrama de Classes" e o restante como texto de apoio, na mesma página ou em seção separada da Wiki.</p>
<hr>
<h2>1. Diagrama de Classes de Domínio</h2>
<p><em>(Insira aqui a imagem <code>diagrama_classes_dominio.png</code>)</em></p>
<hr>
<h2>2. Dicionário de Classes</h2>

Classe | Descrição
-- | --
Assinante | Pessoa que contrata o serviço de assinatura de marmitas, informando seus dados de contato, preferências alimentares e endereço de entrega.
Plano de Assinatura | Opção de contratação oferecida pela plataforma, definindo quantidade de refeições, periodicidade de entrega e valor.
Assinatura | Vínculo contratado pelo Assinante a um Plano em um determinado momento; controla o status (Aguardando Pagamento, Ativa) e o número de protocolo.
Preferência Alimentar | Restrição/preferência alimentar informada pelo Assinante (tradicional, vegetariana, sem lactose), usada para filtrar os pratos apresentados.
Cardápio | Conjunto de pratos disponíveis para seleção em determinado período (cardápio da semana).
Prato | Item alimentar disponível no cardápio, classificado por categoria (principal, acompanhamento ou sobremesa).
Pedido | Composição de pratos escolhidos pelo Assinante dentro de uma Assinatura, com status próprio (ex.: Aprovado).
Item do Pedido | Classe associativa entre Pedido e Prato, registrando a quantidade de cada prato selecionada.
Endereço | Local de entrega das refeições informado pelo Assinante.
Pagamento | Registro da cobrança referente à Assinatura, com valor e status de autorização.
Cartão de Crédito | Meio de pagamento informado pelo Assinante para quitar o valor da assinatura.
Operadora de Cartão de Crédito | Instituição financeira externa (ator secundário do cenário) responsável por autorizar o pagamento.


<h3>Justificativa dos tipos de associação</h3>
<ul>
<li><strong>Composição</strong> (Assinatura–Endereço, Assinatura–Pedido): o Endereço e o Pedido são partes exclusivas de uma Assinatura — não existe sentido de domínio em um Pedido ou Endereço de entrega que sobreviva independentemente da Assinatura que o originou.</li>
<li><strong>Agregação</strong> (Cardápio–Prato): um Prato pode compor cardápios de diferentes semanas; ele não é destruído junto com um Cardápio específico, caracterizando um todo-parte mais fraco.</li>
<li><strong>Classe associativa</strong> (Item do Pedido): a relação entre Pedido e Prato não é suficiente por si só — é necessário registrar um dado próprio da combinação (a quantidade de cada prato dentro daquele pedido específico), o que exige uma classe associativa em vez de uma associação simples.</li>
</ul>
<h2>5. Método Aplicado (resumo)</h2>
<ol>
<li>Leitura do cenário "Assinar Plano de Refeições" (fluxo principal, passos 1–32).</li>
<li>Levantamento dos substantivos candidatos a classes no texto do enunciado.</li>
<li>Eliminação de substantivos irrelevantes ao domínio (ex.: "Sistema", "código de confirmação/SMS" — mecanismo de autenticação transitório) e de atributos disfarçados de classe (ex.: "quantidade de refeições", "valor", "status").</li>
<li>Consolidação da lista final de 12 classes e elaboração do dicionário de classes (seção 2).</li>
<li>Identificação dos atributos relevantes de cada classe (seção 3).</li>
<li>Identificação e nomeação das associações com verbo indicando o sentido de leitura (seção 4).</li>
<li>Definição das multiplicidades em cada extremidade.</li>
<li>Classificação de agregação/composição/classe associativa conforme a semântica de cada relação.</li>
<li>Refinamento do modelo final, representado no diagrama da seção 1.</li>
</ol></body></html>