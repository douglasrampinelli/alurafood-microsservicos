# AluraFood · Pedidos e pagamentos

Como confirmar um pagamento quando o serviço de pedidos está indisponível? Este projeto explora essa questão com serviços Java independentes, descoberta de serviços pelo Eureka e comunicação por HTTP e RabbitMQ.

**Java 17 · Spring Boot · Spring Cloud Gateway · Eureka · OpenFeign · Resilience4j · RabbitMQ · MySQL**

## Mapa da aplicação

| Módulo | Responsabilidade | Endereço local |
| --- | --- | --- |
| [server](server/) | Mantém o registro Eureka | [Painel na porta 8081](http://localhost:8081/) |
| [gateway](gateway/) | Resolve rotas pelo nome registrado no Eureka | http://localhost:8082 |
| [pedidos](pedidos/) | Gerencia os pedidos e seu estado | `pedidos-ms`, porta dinâmica |
| [pagamentos](pagamentos/) | Registra pagamentos e coordena a confirmação | `pagamentos-ms`, porta dinâmica |
| [avaliacao](avaliacao/avaliacao/) | Consome mensagens para o fluxo de avaliações | RabbitMQ |

```mermaid
flowchart TD
    C[Cliente] --> G[Gateway]
    G -. Consulta .-> E[Eureka]
    G --> P[Pagamentos]
    G --> O[Pedidos]
    P -->|HTTP via Feign| O
    P -->|AMQP| R[RabbitMQ]
    R --> A[Avaliação]
    R --> O
```

## Como executar localmente

1. Instale o JDK 17 e inicie o MySQL na porta `3306` e o RabbitMQ na `5672`.
2. Confira os arquivos `src/main/resources/application.properties` de cada módulo. Pedidos e pagamentos usam, respectivamente, `alurafood-pedidos` e `alurafood-pagamento`. A URL permite criar os bancos quando o usuário tem permissão. Caso contrário, crie-os antes de iniciar.
3. Configure credenciais locais com `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD`, `SPRING_RABBITMQ_USERNAME` e `SPRING_RABBITMQ_PASSWORD` nos processos correspondentes.
4. Na raiz do repositório, abra um terminal por linha e execute na ordem abaixo. Aguarde o Eureka iniciar antes dos clientes.

```bash
(cd server && sh mvnw spring-boot:run)
(cd gateway && sh mvnw spring-boot:run)
(cd pedidos && sh mvnw spring-boot:run)
(cd pagamentos && sh mvnw spring-boot:run)
(cd avaliacao/avaliacao && sh mvnw spring-boot:run)
```

No PowerShell, entre na pasta indicada em cada terminal e execute `.\mvnw.cmd spring-boot:run`. O módulo de avaliação fica dois níveis abaixo da raiz.

## Primeira consulta

Confira o registro de `PEDIDOS-MS` e `PAGAMENTOS-MS` no Eureka. O gateway está configurado para descobrir serviços e usar seus nomes em minúsculas. Com as rotas disponíveis, experimente:

```bash
curl -i "http://localhost:8082/pagamentos-ms/pagamentos?page=0&size=10"
```

Se a rota ainda não estiver disponível, consulte o painel do Eureka e teste `/pagamentos` diretamente na porta atribuída à instância. O valor `server.port=0` solicita uma porta livre.

## Operações de pagamentos

Caminhos relativos ao serviço. Pelo gateway, acrescente `/pagamentos-ms` antes do caminho.

| Método | Caminho | Ação |
| --- | --- | --- |
| GET | `/pagamentos` | Listar página de pagamentos |
| GET | `/pagamentos/{id}` | Consultar um pagamento |
| POST | `/pagamentos` | Cadastrar |
| PUT | `/pagamentos/{id}` | Atualizar |
| PATCH | `/pagamentos/{id}/confirmar` | Confirmar e acionar a integração |
| DELETE | `/pagamentos/{id}` | Remover |

## Cadastro e confirmação são etapas distintas

No cadastro, o serviço salva o pagamento com status `CRIADO`. O controlador publica o objeto na exchange do tipo fanout `pagamentos.ex` do RabbitMQ e devolve HTTP 201 com a URL do recurso. A mensagem indica a criação do pagamento. Para confirmar, use a operação PATCH em um registro de teste.

O RabbitMQ distribui a mensagem às filas vinculadas à exchange. Inicie os consumidores antes de criar o pagamento de teste.

| Consumidor | Fila | Configuração |
| --- | --- | --- |
| Pedidos | `pagamentos.detalhes-pedido` | [PedidoAMQPConfiguration](pedidos/src/main/java/br/com/alurafood/pedidos/amqp/PedidoAMQPConfiguration.java) |
| Avaliação | `pagamentos.detalhes-avaliacao` | [AvaliacaoAMQPConfiguration](avaliacao/avaliacao/src/main/java/br/com/alurafood/avaliacao/avaliacao/amqp/AvaliacaoAMQPConfiguration.java) |

A fila de avaliação aponta para a exchange de mensagens mortas `pagamentos.dlx`, com a fila `pagamentos.detalhes-avaliacao-dlq`.

Na confirmação, o [PagamentoService](pagamentos/src/main/java/br/com/alurafood/pagamentos/service/PagamentoService.java) grava `CONFIRMADO` e chama `PUT /pedidos/{id}/pago` via [PedidoClient](pagamentos/src/main/java/br/com/alurafood/pagamentos/http/PedidoClient.java). Nesse caminho, o ID da URL é o **do pedido**. Se a integração falhar e o fallback for acionado, ele grava `CONFIRMADO_SEM_INTEGRACAO` no pagamento existente.

O [PagamentoController](pagamentos/src/main/java/br/com/alurafood/pagamentos/controller/PagamentoController.java) associa a confirmação ao circuit breaker `atualizaPedido`. A configuração define uma janela de três chamadas, mínimo de duas chamadas e espera de 50 segundos no estado aberto. O método de contingência é `pagamentoAutorizadoComIntegracaoPendente`.

Em um ambiente descartável, compare a confirmação de dois pagamentos de teste, um com pedidos disponível e outro com o serviço parado. Verifique o estado em `GET /pagamentos` e os logs antes de repetir qualquer chamada. A consulta por ID também depende de pedidos para obter os itens. Uma resposta da API de pagamentos, sozinha, não comprova a atualização do pedido.

## Testes

Dentro de cada módulo, use `sh mvnw test` ou `.\mvnw.cmd test`. Testes que carregam o contexto Spring podem exigir a infraestrutura local.
