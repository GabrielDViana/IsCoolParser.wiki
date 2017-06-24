Data|Versão|Descrição|Autor
-----|------|---------|-------|
23/06/2017|1.0|Criação do documento|Stefania Bezerra|
23/06/2017|1.1|Descrição da Arquitetura|Stefânia Bezerra|
23/06/2017|1.2|Deescrição do estilo arquitetural e do tipo de framework|Lucas Rufino|

-----------

## Estilo Arquitetural

O modelo arquitetural empregado para o contexto é o N-Camadas, onde a aplicação possui três camadas lógicas. Seus módulos são:

* **Grabber:** Captura do HTML.
* **Reader:** Leitura de dados coletados pelo HTML.
* **Resources:** Recursos para utilização de expressões regulares e URL's.

## Tipo de Framework

Como trata-se de um framework pouco customizavel, onde o usuário apenas utilizará suas funcionalidades sem saber o processo que ocorre para a obtenção do dado a ser retirado, nosso framework será do tipo **caixa preta**.
