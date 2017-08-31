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

* CoreDNS  
  
* Romana  
 
* Ansible  

* Jenkins  
 
* Oracle cloud  

* docker  

* rocana  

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
A figura (landscape), tema da aula, apresenta conjunto significativo de produtos e serviços. Escreva um texto explicando porque você teria interesse, ou não, em conhecer boa parte dos produtos e serviços contidos na figura. **Redação
