# Aula 5 - 30/08/2017
Responder as questões abaixo, com base no diagrama https://github.com/cncf/landscape (versão 0.9.6):  
#### (a) quantos produtos/serviços existem na figura? 
297
#### (b) quantos produtos/serviços você conhece?  
2 (GitHub e Travis) 
#### (c) selecione 10 produtos/serviços que você NÃO conhece e ambiente-se com o que eles oferecem, escreva um resumo de um parágrafo para cada um dos 10 desconhecidos;  

* MongoDB  
MongoDB é um dos mais populares de banco de dados. E disparado o mais famoso NoSQL no mercado. O mesmo é open-source e escrito em C ++. MongoDB é um banco de dados orientado a documentos que armazena dados em documentos JSON com esquema dinâmico. Isso significa que você pode armazenar seus registros sem se preocupar com a estrutura de dados, como o número de campos ou tipos de campos para armazenar valores. Os documentos do MongoDB são semelhantes aos objetos JSON. MongoDB é um banco de dados multi-plataforma NoSQL.  

* Google Registry  
É uma ferramenta que oferece e registra domínios de páginas e aplicações web.

* Apache brooklyn  
Modelagem Blueprints descreve seu aplicativo, armazenado como arquivos de texto no controle de versão
Componha as dezenas de componentes suportados ou seus próprios componentes usando bash, Java, Chef...  
Implanta componentes configurados e integrados em várias máquinas automaticamente. Gerenciar e monitorar as métricas da aplicação chave; Escala para atender a demanda; Reinicia e substitui componentes com falha.  

* Hystrix  
  O Hystrix implementa o padrão Circuit Breaker, que de forma bem rápida é um failover para chamadas entre micro serviços, ou seja, caso um micro serviço estiver fora do ar um método de fallback é chamado e aquela enxurrada de falhas é evitada.
* Romana  
 A Romana é uma nova solução de rede definida por software (SDN) especificamente projetada para o estilo arquitetônico do Cloud Native. O resultado desse foco é que as redes em nuvem da Romana são menos dispendiosas para serem construídas, mais fáceis de operar e oferecer maior desempenho que as redes de nuvem criadas usando projetos SDN alternativos.  

* Ansible  
A biblioteca Ansible de módulos de suporte à nuvem facilita a provisão de instâncias, redes e infraestrutura de nuvem completa. O mesmo idioma de Playbook simples é usado para implantação de aplicativos e automação de virtualização on-prem, também prevê sua infra-estrutura e aplica a configuração correta para ela. Ansible garante que as implantações em nuvem funcionem perfeitamente em nuvem pública, privada ou híbrida com a mesma facilidade possível para criar um único sistema.

* Jenkins  
 O Jenkins é uma ferramenta multiplataforma Open Source voltada para a integração contínua, baseada no projeto Hudson. Basicamente o Jenkins funciona como um servidor de integração continua onde é possível programar Jobs para diversos projetos, inclusive sendo possível criar integrações entre esses Jobs. 

* Oracle cloud  
Serviço integrado para monitoramento, gerenciamento e análise na nuvem projetado para ajudar a aumentar a estabilidade da TI, evitar falhas de aplicativos, aumentar a agilidade das DevOps e reforçar a segurança em todo o seu portfólio de aplicativos e infraestrutura.

* docker  
Docker é uma plataforma Open Source escrito em Go, que facilita a criação e administração de ambientes isolados. Possibilita o empacotamento de uma aplicação ou ambiente inteiro dentro de um container, e a partir desse momento o ambiente inteiro torna-se portável para qualquer outro Host que contenha o Docker instalado.
* ZIPKIN  
Zipkin é um sistema de rastreamento distribuído. Isso ajuda a reunir dados de tempo necessários para solucionar problemas de latência em arquiteturas de microserviços. Ele gerencia tanto a coleção quanto a pesquisa desses dados. O design da Zipkin é baseado no papel do Google Dapper.  

#### (d) crie na wiki de resposta uma entrada para cada tópico “maior”, ou seja, um para App Definition & Development, um para Orchestration & Management e assim por diante;  
* App Definition & Development
* Orchestration & Management
* Runtime
* Provisioning
* Public Cloud
* Platforms
* Observabilit & Analysis
#### (e) para cada um dos tópicos “maiores” (identificados no item acima), acrescente as subdivisões, quando houver, por exemplo, para o tópico “maior” Runtime, acrescente a subdivisão “Cloud-Native Storage”, “Container Runtime” e “Cloud-Native Network”;  
* App Definition & Development
  - Database & Data Warehouse
  - Streaming
  - SCM
  - Registry Services
  - Application Definition
* Orchestration & Management
  - Scheduling & Orchestration
  - Coordination & Service Discovery
  - Service Management
* Runtime
  - Cloud-Native Storage
  - Container Runtime
  - Cloud-Native Network
* Provisioning
  - Bare Metal
  - Infr. Automation
  - Host Management / Tooling
  - CI / CD
  - CI / CD Security
* Public Cloud
* Platforms
  - PaaS / Container Service
  - Serverless / Event-based
* Observabilit & Analysis
  - Monitoring
  - Logging
  - Tracing
#### (f) para cada uma das subdivisões identificadas acima, ou tópico “maior” quando este não possuir subdivisão, identifique um produto/serviço que seria o que você selecionaria para um dado projeto que você tem em mente (crie em sua mente um projeto de desenvolvimento de software caso não já possua um);  
* App Definition & Development
  - Database & Data Warehouse  
      MongoDB
  - Streaming  
      HERON
  - SCM  
      Bitbucket
  - Registry Services  
      Google Registry
  - Application Definition  
      Apache brooklyn
* Orchestration & Management
  - Scheduling & Orchestration  
      Nomad
  - Coordination & Service Discovery  
      CoreDNS
  - Service Management  
      Hystrix
* Runtime
  - Cloud-Native Storage  
      MINIO
  - Container Runtime  
      cri-o
  - Cloud-Native Network  
      Romana
* Provisioning
  - Bare Metal  
      Scaleway
  - Infr. Automation  
      Infrakit
  - Host Management / Tooling  
      Ansible
  - CI / CD  
      Jenkins
  - CI / CD Security  
      Twistlock
* Public Cloud  
      Oracle cloud
* Platforms
  - PaaS / Container Service  
      docker
  - Serverless / Event-based  
      PubNub BLOCKS
* Observabilit & Analysis
  - Monitoring  
      rocana
  - Logging  
      Loom Systems
  - Tracing  
      ZIPKIN

# Atividade Supervisionada
A figura (landscape), tema da aula, apresenta conjunto significativo de produtos e serviços. Escreva um texto explicando porque você teria interesse, ou não, em conhecer boa parte dos produtos e serviços contidos na figura.  
  
Por categorizar muitos dos produtos e serviços no espaço nativo da nuvem a figura apresenta várias opções para a se escolher os produtos que mais se adequem com a aplicação a ser desenvolvida. Tenho interesse em  conhecer boa parte desses produtos pois isso facilitará as tomadas de decisões pelas tecnologias e ferramentas seriam mais viáveis para o desenvolvimento de uma aplicação.