# Visão geral

## Escolha de arquitetura
A arquitetura do projeto é baseada em SOA(arquitetura orientada a serviços), onde o projeto **Livretec**, é onde esta as interfaces dos serviços usadas em todas as aplicações alem do dos modelos de dados usado. A ideia por trás da escolha dessa arquitetura, é a possibilidade de abstrair os serviços de uma forma em que as aplicações apenas chamem eles sem saber suas implementações, fazendo com que seja possível migrar modificar a forma com que um serviço funciona internamente sem precisar modificar suas chamadas, por exemplo sera possível testar os serviços tanto de forma remota quanto local, porque no GIB, o cliente gRPC terá a mesma interface que o serviço funcionando localmente, assim, não precisando implementar duas vezes os testes. 

##