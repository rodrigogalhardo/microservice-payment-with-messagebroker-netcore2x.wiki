Objetivo: Demonstrar como atingir o objetivo de ter uma aplicação de microservices para transacionar filas de pagamentos, baixa de produtos em estoque.

** Por padronização de boas práticas a documentação em nível de código é escrita em Inglês, para facilitar uma equipe multi diciplinar em caráter de cultura. 

Vamos a o começo de tudo :)

Introdução
O monólito. Por definição, um monólito é uma característica geológica que consiste em uma única pedra maciça ou rocha, como uma montanha ou um único pedaço de rocha colocado ou dentro de um monumento ou edifício. A erosão geralmente expõe essas formações geológicas, que são geralmente feitas de rocha metamórfica muito dura e sólida.

Como a maioria dos fãs de ficção científica sabe; o termo monolito tornou-se parte da cultura pop em 1968 através do filme de Stanley Kubrick 2001: Uma Odisséia no Espaço . O filme de Kubrick apresentou um elegante monolito preto, um dos ícones mais marcantes do cinema e da história da arte. Mas o que era esse monolito negro retratado no filme?

Em um momento sublime, o monólito preto parece inspirar os pré-humanos a descobrir a tecnologia e olhar para as estrelas. Quando os macacos vêem primeiro o monólito negro, estão experimentando um momento demasiado humano do sublime; o sentimento simultâneo de espanto, admiração e terror ao olhar para algo majestoso e misterioso que parece subjugar sua razão e percepções sensoriais. É difícil dizer o que Kubrick estava tentando nos dizer; talvez a mensagem seja simples, pois o monólito negro representa a esperança para a espécie humana.

Monolitos de software
Na engenharia de software, um aplicativo monolítico descreve um aplicativo de software de uma ou várias camadas no qual uma grande parte da base de código é combinada em um único programa ou componente a partir de uma única plataforma. Um aplicativo monolítico descreve um aplicativo de software projetado sem modularidade. A modularidade é desejável em geral, uma vez que suporta a reutilização de partes da lógica da aplicação e também facilita a manutenção, permitindo a reparação ou substituição de partes da aplicação sem requerer uma substituição por atacado.

Aplicativos monolíticos são um caminho natural para um aplicativo evoluir. A maioria das aplicações começa com um único objetivo ou um pequeno número de objetivos relacionados. Com o tempo, os recursos são adicionados ao aplicativo para suportar as necessidades de negócios. Infelizmente, os monólitos são imperfeitos de muitas maneiras e, eventualmente, tornam-se muito grandes e caros demais para serem atualizados e tornam-se difíceis de implantar e, em última instância, muito arriscados para substituir e modernizar.

Bons exemplos de sistemas monolíticos podem ser encontrados no governo federal e em grandes instituições bancárias e de seguros. Muitas dessas instituições contam com sistemas ineficientes, caros, frágeis e com décadas de existência, aos quais mais de 75% de seu orçamento total de TI é alocado. Algumas agências tentaram modernizar esses enormes sistemas herdados com pouco ou nenhum sucesso.

Claro que não parou por aí. Através da proliferação da internet, aplicativos têm sido cada vez mais escritos para a World Wide Web. Infelizmente, as tecnologias usadas para o desenvolvimento de aplicativos da Web ao longo dos anos violaram princípios de engenharia de software bem conhecidos no rescaldo de grandes sistemas legados. Agora temos grandes aplicações web legadas que contêm montanhas de código espaguete que foram desenvolvidas nos últimos quinze anos. A modernização desses sistemas será um desafio no futuro.

Arquitetura de microsserviços
Como uma alternativa ao desenvolvimento de aplicações de software monolíticas, surgiu recentemente uma nova técnica de desenvolvimento arquitetural chamada microservices. Microservices é uma técnica de desenvolvimento de software; uma variante da arquitetura orientada a serviços (SOA) que estrutura um aplicativo como uma coleção de serviços fracamente acoplados. Em uma arquitetura de microsserviços, os serviços são leves. O benefício de decompor um aplicativo em diferentes serviços menores é que ele melhora a modularidade. Isso torna o aplicativo mais fácil de entender, desenvolver, testar, implantar e se tornar mais resiliente à erosão arquitetônica.

Cada microsserviço é um pequeno aplicativo que possui sua própria arquitetura que pode ser desenvolvida, testada e implementada individualmente sem afetar outras partes do aplicativo.

Projeto e planejamento de microsserviços
Portanto, a promessa da arquitetura de microsserviços é ótima. Infelizmente, ainda não há consenso sobre as propriedades dos microsserviços, e também está faltando uma definição oficial. Algumas das características definidoras que são freqüentemente citadas incluem:

Os serviços em uma arquitetura de microsserviço (MSA) geralmente são processos que se comunicam em uma rede para cumprir uma meta usando protocolos independentes de tecnologia, como HTTP.
Os serviços em uma arquitetura de microsserviço são implantáveis ​​de forma independente.
Os serviços são fáceis de substituir.
Os serviços são organizados em torno de recursos e funções, como logística, faturamento, etc.
Os serviços podem ser implementados usando diferentes linguagens de programação, bancos de dados, hardware e software, dependendo do que se encaixa melhor.
Os serviços são pequenos, habilitados para mensagens, delimitados por contextos, desenvolvidos autonomamente, implantados independentemente, descentralizados e criados e lançados com processos automatizados.
Com tudo isso dito, é óbvio que existem desafios e complexidades arquitetônicas em relação ao desenvolvimento e implementação de uma arquitetura de microsservos bem projetada. Um bom plano e design são necessários.

Aplicativo de Amostra


O exemplo de aplicativo para este artigo é um aplicativo mini ERP que consiste em vários microsserviços de backend e vários serviços de fila de mensagens de back-end que atendem a um aplicativo front-end Angular 6. Os seguintes microsserviços formam o aplicativo de amostra:

Microservice da API da Web de gerenciamento de contas
Microservice da API da Web de gerenciamento de inventário
Microservice da API da Web do Sales Order Management
Microservice de API da Web de gerenciamento de pedidos de compra 

Além disso, os seguintes serviços de enfileiramento de mensagens também estão incluídos no aplicativo de exemplo: 
Serviço de Enfileiramento de Mensagens do Gerenciamento de Inventário
Serviço de enfileiramento de mensagens do Sales Order Management
Serviço de Enfileiramento de Mensagens do Gerenciamento de Pedidos de Compra
Serviço de enfileiramento de mensagens de gerenciamento de log
Microservices da Aplicação de Amostra
A capacidade de desacoplamento do monolito é difícil. Decidir qual capacidade de dissociar em um microsserviço é um dos desafios arquitetônicos da decomposição de um aplicativo monolítico em um ecossistema de microsserviços. Uma das perguntas mais freqüentes com a implementação de uma arquitetura de microsserviços é sobre tamanho e granularidade: quão pequenos devem ser os microsserviços, se um software for dividido em vários microsserviços ou construído como um único.

No design de microsserviço do microsserviço Gerenciamento de Pedidos de Vendas, combinei a funcionalidade de manter clientes e inserir pedidos de vendas. Essas duas partes da funcionalidade parecem estar relacionadas. Pode-se argumentar que a manutenção de clientes deve ser um microsserviço separado de entrada de pedidos de vendas.

Encontrar os limites de domínio em um monolito legado é uma arte e uma ciência. No grande esquema das coisas, você tem que ter cada arquitetura com um grão de sal e criar um design que funcione melhor para sua aplicação. Como regra geral, a aplicação de técnicas de projeto dirigidas por domínio para encontrar os contextos delimitados definindo limites de microsserviços é um bom ponto de partida.

Comunicações Inter-Process Microservices
Contanto que você construa um monolito, você não precisa pensar muito sobre como seus módulos se comunicam entre si. Por outro lado, a implementação de um microsserviço pode parecer fácil no começo. Seu tamanho e foco menores em uma tarefa específica reduz sua complexidade e simplifica muito mais a compreensão do que o monolito típico. Mas isso muda rapidamente quando você precisa implementar vários serviços que dependem uns dos outros e precisam se comunicar uns com os outros e compartilhar dados.

Não há uma solução, mas várias. Um aplicativo baseado em microsserviços é um sistema distribuído em execução em vários processos ou serviços, geralmente em vários servidores ou hosts. Cada instância de serviço é tipicamente um processo. Portanto, os serviços devem interagir usando um protocolo de comunicação entre processos, como HTTP, AMQP ou um protocolo binário, como o TCP, dependendo da natureza de cada serviço.

Mensagens entre microsserviços com enfileiramento de mensagens
A maioria pensa que construir microsserviços é baseado no mesmo princípio que o REST com um serviço web JSON. Claro, esse é o método mais comum. Isso tem algumas vantagens, mas também tem muitas desvantagens. Por exemplo, e se o serviço chamado travar e não puder responder? Seu serviço de cliente precisa implementar algum tipo de reconexão ou falha na lógica, caso contrário, você corre o risco de perder solicitações e informações. Uma arquitetura de nuvem deve ser resiliente e se recuperar graciosamente de falhas.

Uma alternativa e complementar às solicitações HTTP são as filas de mensagens. O uso de enfileiramento de mensagens é, na verdade, uma solução bastante antiga (como a tecnologia Microsoft Message Queuing (MSMQ)) ao lidar com vários serviços de intercomunicação. O enfileiramento de mensagens é um método pelo qual um processo pode trocar ou transmitir dados usando uma interface para uma fila de mensagens gerenciada pelo sistema. Uma fila de mensagens pode ser criada por um processo e usada por vários processos que lêem e / ou escrevem mensagens para e da fila.

O serviço de enfileiramento de mensagens consiste em vários componentes, como:

Mensagem : um pacote de informações, geralmente composto de duas partes; cabeçalhos, contendo metadados e um corpo, contendo um pacote binário contendo a própria mensagem real
Produtor : quem cria e envia uma mensagem
Consumidor : quem recebe e lê uma mensagem
Fila : um canal de comunicação que enfileira mensagens para recuperação posterior por um ou mais consumidores
Exchange : um agregador de fila que roteia mensagens para filas com base em alguma lógica predefinida
Usando filas de mensagens, você pode enviar, armazenar e receber mensagens entre componentes do aplicativo em qualquer volume, sem perder mensagens ou exigir que outros serviços estejam sempre disponíveis. As filas de mensagens oferecem várias opções que permitem especificar como as mensagens são entregues, priorizadas e protegidas.

Com a proliferação da tecnologia de nuvem, há várias decisões de design e arquitetura a serem escolhidas. Por exemplo, a Microsoft oferece seu Barramento de Serviço do Azure para mensagens em nuvem altamente confiáveis ​​entre aplicativos e serviços. Além disso, a Amazon lançou recentemente um novo serviço chamado Amazon MQ , um serviço gerenciador de mensagens gerenciado para o Apache ActiveMQ; um message broker de código aberto e de nível corporativo compatível com a maioria dos protocolos padrão da indústria. A Amazon escolheu o ActiveMQ, pois ele suporta a maioria dos protocolos padrão do setor.

Corretor de Mensagens RabbitMQ
O exemplo de aplicativo ERP foi escrito usando o Microsoft .NET Core 2.1 com a idéia de desenvolver um aplicativo que pode ser portado em várias plataformas, incluindo a execução em servidores Windows e Linux. Em conformidade com a manutenção da portabilidade, eu estava procurando por uma tecnologia de enfileiramento de mensagens portátil. Na minha pesquisa me deparei com RabbitMQ.

RabbitMQ é um corretor de mensagens de código aberto naquela suporta o protocolo AMQP ( Advanced Message Queuing Protocol ). O AMQP é um protocolo de camada de aplicação padrão aberto para middleware orientado a mensagens. Os recursos definidores do AMQP são orientação de mensagens, enfileiramento, roteamento (incluindo ponto-a-ponto e publicação e assinatura), confiabilidade e segurança.

O RabbitMQ é leve e fácil de implementar no local e na nuvem. O RabbitMQ também pode ser implementado para atender aos requisitos de alta disponibilidade e alta escala, e é executado em muitos sistemas operacionais e ambientes de nuvem.

Metas e Decisões Arquiteturais do Serviço de Enfileiramento de Mensagens
Depois de muita pesquisa, desenvolvi o seguinte design de microsserviço para o aplicativo de amostra:

A aplicação Web front-end será uma aplicação única Angular 6 com cada módulo lento carregado como módulos angulares separados. Ao decidir desenvolver seu front-end; uma abordagem de front ends separados para cada serviço poderia ser escolhida.
Cada microsserviço terá seu próprio banco de dados SQL-Server dedicado com um único contexto de banco de dados do Entity Framework Core.
Cada microsserviço será autossuficiente e não ultrapassará fronteiras nem fará chamadas remotas para outros microsserviços.
Cada banco de dados de microsserviço manterá cópias separadas de tabelas de banco de dados nas quais dados compartilhados entre microsserviços são necessários.
Cada transação de microsserviço seguirá o padrão de design Unidade de Trabalho com suporte a ACID (Atomicity, Isolamento de Consistência, Durabilidade) do banco de dados, com cada transação totalmente confirmada ou rolada no banco de dados dentro de um escopo de uma transação de banco de dados.
Cada microsserviço registrará as transações de entrada e saída em cada transação e dentro de cada banco de dados, e as cargas úteis da fila de mensagens serão armazenadas nas tabelas de transações de entrada e saída.
Cada microsserviço terá um processo de segundo plano separado para enviar, receber e processar mensagens da fila de mensagens.
Cada mensagem da fila de mensagens terá um ID de transação exclusivo para identificar exclusivamente cada mensagem e evitar o processamento da mesma mensagem mais de uma vez.
Cada transação será processada em ordem sequencial de criação (ID de transação) para ajudar a manter a integridade dos dados. Dependendo da natureza das transações do seu aplicativo, isso pode não ser um requisito.
Cada serviço de enfileiramento de mensagens em segundo plano será executado em um aplicativo de console multithread separado e interagirá diretamente com o RabbitMQ.
O RabbitMQ será fracamente acoplado aos componentes da API da Web e não será implementado em nenhum processo da API da Web.
Será criado um serviço de enfileiramento de mensagens de registro e um banco de dados de registro. Todas as mensagens da fila de mensagens que são enviadas e recebidas através do RabbitMQ serão salvas em um banco de dados central de registro para registrar, monitorar e reconhecer mensagens.
A partir do serviço de enfileiramento de mensagens de registro, as mensagens de confirmação serão enviadas de volta à fila de microserviço de origem para indicar que as mensagens foram processadas com êxito.
Cada microsserviço processará as mensagens de confirmação e após o recebimento; as mensagens de entrada e de saída serão arquivadas nas tabelas de histórico da fila de mensagens dentro de cada banco de dados de microsserviço dedicado.
As filas de mensagens serão duráveis ​​e persistentes; as mensagens não se perderão nas reinicializações do agente de serviços.
O SignalR será usado para o processamento de mensagens em tempo real entre o serviço de enfileiramento de mensagens de back-end e o aplicativo da API da Web.
Agora que teremos tudo isso, agora podemos percorrer alguns dos códigos do aplicativo ERP de amostra.

API da Web de login de gerenciamento de conta
Cada microsserviço do aplicativo de amostra será protegido e protegido usando um token da Web JSON. Um JSON Web Token (JWT) é um padrão aberto (RFC 7419) que define uma maneira compacta e autocontida para transmitir com segurança informações entre as partes como um objeto JSON. Essas informações podem ser verificadas e confiáveis ​​porque são assinadas digitalmente. Um JWT pode ser assinado usando um segredo (com o algoritmo HMAC) ou com um par de chaves pública / privada usando RSA ou ECDSA.

Para efetuar login no aplicativo de amostra, o método de ação do controlador de login da API da Web de Gerenciamento de Contas será executado com as credenciais do usuário (endereço de email e senha) sendo passadas da solicitação da Web do cliente e o método de ação continuará chamando o Gerenciamento de Contas serviço de negócios para validar o usuário no banco de dados de Gerenciamento de Contas.

Após o login bem-sucedido, um token JSON será gerado e retornará ao aplicativo cliente, onde ele será mantido e salvo no armazenamento local do cliente. O token da Web JSON será incluído no cabeçalho de cada solicitação HTTP do cliente feita para qualquer ponto final da API da Web do aplicativo de amostra.

  /// < summary > 
  /// Login 
  /// < / summary > 
  /// < param    name = "accountDataTransformation" > < / param > 
  /// < retorna > < / retorna > 
  [HttpPost]
 [Route ( " Login" )]
 public async Task<IActionResult> Login ([FromBody] AccountDataTransformation accountDataTransformation)
 {
     ResponseModel <AccountDataTransformation> returnResponse = 
 novo ResponseModel <AccountDataTransformation> ();
     try
     {
         returnResponse = aguardar _accountBusinessService.Login (accountDataTransformation);
         if (returnResponse.ReturnStatus == true )
         {
             int userId = returnResponse.Entity.UserId;
             int accountId = returnResponse.Entity.AccountId;
             string firstName = returnResponse.Entity.FirstName;
             string lastName = returnResponse.Entity.LastName;
             string emailAddress = returnResponse.Entity.EmailAddress;
             string companyName = returnResponse.Entity.CompanyName;

             string tokenString = TokenManagement.CreateToken (
 userId, firstName, lastName, emailAddress, accountId, companyName);

             returnResponse.Entity.IsAuthenicated = true ;
             returnResponse.Entity.Token = tokenString;

             return Ok (returnResponse);

          }
          else
          {
             return BadRequest (returnResponse);
          }

     }
     catch (exceção ex)
     {
          returnResponse.ReturnStatus = false ;
          returnResponse.ReturnMessage.Add (ex.Message);
          return BadRequest (returnResponse);
     }

 } 
Geração de token Web JSON
O Microsoft .NET Core 2.1 tem um forte suporte para gerar e validar um token da Web JSON. O método CreateToken abaixo usa as credenciais e as informações da conta do usuário e cria informações de declaração que serão armazenadas no token, incluindo o ID da conta do usuário, o ID do usuário, o nome, o sobrenome e o nome da empresa. Esta informação será usada para autenticar o usuário em cada solicitação HTTP. Depois que as informações de reivindicação são criadas, o token pode ser assinado e retornado como uma string criptografada na resposta da API da Web.


Configuração da API da Web do ASP.NET Core 2.1 e inicialização
Os aplicativos ASP.NET Core 2.1 usam uma classe de inicialização para configurar os serviços de aplicativos e seu pipeline de processamento de solicitações HTTP. A arquitetura ASP.NET Core 2.1 apresenta um sistema de middleware, que são partes de código que lidam com solicitações e respostas. Os componentes de middleware estão encadeados entre si para formar um pipeline. As solicitações de entrada são passadas pelo pipeline, onde cada middleware tem a chance de fazer algo com a solicitação antes de passar a solicitação para o próximo componente de middleware. As respostas de saída são passadas pelo pipeline, na ordem inversa.

A arquitetura de middleware é a peça fundamental para transformar o ASP.NET Core 2.1 em uma estrutura enxuta e composta para a criação de aplicativos da Web e da nuvem que podem funcionar no sistema operacional Windows, Mac e Linux. Essencialmente, você tem controle total sobre qual funcionalidade será incluída na configuração do seu aplicativo da web.

  public class StartUp
 {
     public StartUp (IConfiguration configuracao)
     {
         Configuração = configuração;
     }

     public Configuracao IConfiguration { get ;  }

     /// < resumo > 
  /// Este método é chamado pelo tempo de execução.  Use este método para adicionar serviços ao contêiner. 
  /// < / summary > 
  /// < param    name = "services" > < / param > 
  public void ConfigureServices (serviços IServiceCollection)
     {
          
         CorsPolicyBuilder corsBuilder = novo CorsPolicyBuilder ();

         corsBuilder.AllowAnyHeader ();
         corsBuilder.AllowAnyMethod ();
         corsBuilder.AllowAnyOrigin ();
         corsBuilder.AllowCredentials ();

         services.AddCors (options = >
         {
             options.AddPolicy ( " SiteCorsPolicy" , corsBuilder.Build ());
         });

         ConnectionStrings connectionStrings = new ConnectionStrings ();
         Configuração.GetSection ( " ConnectionStrings" ) .Bind (connectionStrings);

         services.AddDbContext <AccountManagementDatabase> (
 options = > options.UseSqlServer (
 Configuration.GetConnectionString ( " PrimaryDatabaseConnectionString" )));
            
         // 
         // Injeção de Dependência Integrada
         // 

         services.AddTransient <IAccountManagementDataService, AccountManagementDataService> ();

         services.AddTransient <IAccountManagementBusinessService> (provider = >
         novo AccountManagementBusinessService (provedor
 .GetRequiredService <IAccountManagementDataService> (), connectionStrings));

         services.AddAuthentication (JwtBearerDefaults.AuthenticationScheme) .AddJwtBearer (options = >
         {
             options.TokenValidationParameters = new TokenValidationParameters
             {
                 ValidateIssuer = false ,
                 ValidateAudience = false ,
                 ValidateLifetime = true ,
                 ValidateIssuerSigningKey = true
                 ValidIssuer = " https://codeproject.microservices.com" ,
                 ValidAudience = " https://codeproject.microservices.com" ,
                 IssuerSigningKey = new SymmetricSecurityKey (Codificação.ASCII.GetBytes (
 " CodeProject.Shared.Common.TokenManagement" ))
             };
         });

         services.AddScoped <SecurityFilter> ();

         services.AddMvc (). SetCompatibilityVersion (CompatibilityVersion.Version_2_1);

 services.AddSignalR ();

     }

     // Esse método é chamado pelo tempo de execução.  Use este método para configurar o pipeline de solicitação de HTTP.
     public void Configure (aplicativo IApplicationBuilder, IHostingEnvironment env)
     {
           
         app.UseCors ( " SiteCorsPolicy" );
         app.UseAuthentication ();

         if (env.IsDevelopment ())
         {
             app.UseDeveloperExceptionPage ();
         }
         outro
         {
             app.UseHsts ();
         }

         app.UseHttpsRedirection ();

         app.UseMvc ();
     }  
 } 
Na classe de inicialização acima do aplicativo da API da Web Gerenciamento de Contas, os seguintes itens estão sendo configurados:

Configuração de Política do CORS - O aplicativo de amostra fará solicitações da web de origem cruzada. O componente de middleware CORS é necessário para manipular pedidos de origem cruzada para o aplicativo. Uma política de origem cruzada pode ser especificada ao incluir o componente de middleware CORS.
Configuração do banco de dados - As seqüências de conexão do banco de dados podem ser recuperadas das configurações do JSON do aplicativo e inseridas no pipeline durante a inicialização, além de configurar o Entity Framework Core DbContext e seu provedor de banco de dados (nesse caso, o provedor do SQL Server está sendo configurado).
Injeção de Dependência - O ASP.NET Core 2.1 suporta o padrão de design de software de injeção de dependência (DI), que é uma técnica para obter Inversão de Controle (IoC) entre classes e suas dependências. O aplicativo da API da Web Gerenciamento de Contas é fracamente acoplado e requer um serviço comercial de Gerenciamento de Contas e um serviço de dados de Gerenciamento de Contas. Esses dois serviços implementam uma interface e são automaticamente injetados no construtor do controlador de API da Web do Gerenciamento de Contas.
Autenticação de token de portador JWT - A adição de autenticação de token à sua API da Web no ASP.NET Core é fácil graças ao componente de middleware JwtBearerAuthentication incluído na estrutura. Isso permite que você configure como os tokens da Web JSON são autenticados e configurados.
Filtros de Ação - Os filtros no ASP.NET Core 2.1 permitem que você execute código antes ou depois de estágios específicos no pipeline de processamento de solicitações. Para o aplicativo de amostra, o token da web JSON do usuário será analisado em cada solicitação da web para extrair informações de declaração sobre o usuário.
Adicionar MVC - Adicionar MVC ao pipeline de execução de solicitação garantirá que todas as solicitações para seu aplicativo da Web sejam roteáveis ​​para a estrutura do MVC, o que significa que você pode usar controladores, visualizações e qualquer outra coisa contida na implementação do MVC.
Add SignalR - Adiciona suporte para a estrutura SignalR que facilita o desenvolvimento da funcionalidade web em tempo real. O SignalR permite a comunicação bidirecional entre o servidor e o cliente. Servidores podem enviar conteúdo para clientes conectados instantaneamente.
O ASP.NET Core 2.1 é fornecido com um contêiner de injeção de dependência interno simples. Injeção de dependência está no núcleo do ASP.NET Core 2.1. Ele permite que os componentes em seu aplicativo tenham testabilidade aprimorada e tornem seus componentes fracamente acoplados e adicionem extensibilidade.

Ao configurar a injeção de dependência, é essencial que você entenda o gerenciamento da vida útil das dependências do seu aplicativo. Ao registrar suas dependências com o contêiner de injeção de dependência padrão do ASP.NET Core 2.1, você precisa pensar sobre o gerenciamento vitalício. Você deve ter notado o uso de métodos diferentes para registrar dependências como services.AddScoped e services.AddTransient na classe de inicialização acima.

Há três vidas úteis de serviços na Injeção de Dependências do ASP.NET Core 2.1:

Serviços temporários são criados toda vez que são injetados ou solicitados. Uma nova instância do objeto será criada em cada solicitação HTTP.
Os serviços com escopo serão fornecidos toda vez que a dependência for resolvida dentro da mesma solicitação de HTTP. Você pode pensar nisso como um singleton no contexto de uma solicitação da web.
Serviços Singleton são criados por contêiner DI. Isso geralmente significa que eles são criados apenas uma vez por aplicativo e usados ​​durante toda a vida útil do aplicativo. Isso é o mesmo que implementar o padrão singleton.
O aplicativo ERP de amostra é um aplicativo sem estado, pois os encadeamentos e objetos são criados e destruídos em cada solicitação da web. Com isso em mente, as dependências comerciais e de acesso a dados do aplicativo foram criadas com uma vida útil transitória.

Configurando os pontos de extremidade da API da Web do ASP.NET Core 2.1
Com o pipeline .NET Core 2.1 configurado na classe de inicialização, você pode proteger os terminais da API da Web do aplicativo. No código abaixo para o controller Sales Order, os seguintes itens estão configurados:

Filtro de ação - O filtro de ação SecurityFilter é adicionado ao controlador que executará um trecho de código antes de executar cada um dos métodos de ação do controlador.
Autorização - O atributo Authorize é adicionado para realizar a autenticação JSON Web Token.
EnableCors - A ativação do CORS implementará a política do CORS como ela foi configurada na classe de inicialização.
Injeção de Dependência - Injetará automaticamente o Serviço de Negócios de Gerenciamento de Inventário através do construtor do controlador. Um contexto SignalR também será injetado através do construtor.
Hide   Copy Code
  [ServiceFilter ( typeof (SecurityFilter))]
 [Autorizar]
 [Route ( " api / [controlador]" )]
 [EnableCors ( " SiteCorsPolicy" )]
 [ApiController]
 classe pública SalesOrderController: ControllerBase
 {
     private readonly IInventoryManagementBusinessService _inventoryManagementBusinessService;

     IHubContext privado <MessageQueueHub> _messageQueueContext;

     /// < resumo > 
  /// Sales Controller 
  /// < / summary > 
  SalesOrderController público (IInventoryManagementBusinessService inventoryManagementBusinessService,
 IHubContext <MessageQueueHub> messageQueueContext)
     {
         _inventoryManagementBusinessService = inventoryManagementBusinessService;
         _messageQueueContext = messageQueueContext;
     }

 } 
Analisando o JSON Web Token
Quando você configura o ASP.NET Core 2.1 para usar a autenticação de token de portador JWT , você terá acesso às informações de declaração fornecidas no token em cada solicitação da web. Como configurado anteriormente na inicialização e no nível da classe do controlador, o ActionFilter abaixo será executado antes da execução de cada método de ação do controlador da API da Web. O ASP.NET Core 2.1 expõe o HttpContext . Propriedade do usuário como um objeto ClaimsPrincipal . O objeto Usuário é automaticamente preenchido pelo ASP.NET Core com informações de declaração do token da Web JSON.

O filtro de ação abaixo extrai as declarações fornecidas no token da Web JSON que foi incluído no cabeçalho da solicitação HTTP e as grava em uma classe SecurityModel . A classe SecurityModel é adicionada ao contexto HTTP para que o método de ação do controlador da API da Web possa referenciar as informações de declaração e encaminhar essas informações para os componentes de acesso de negócios e dados para filtrar e proteger dados no nível do usuário e da conta.

Hide   Shrink    Copy Code
  classe pública SecurityFilter: IAsyncActionFilter
 {
     /// < resumo > 
  /// Filtro de ação 
  /// < / summary > 
  /// < param    name = "contexto" > < / param > 
  /// < param    name = "next" > < / param > 
  /// < retorna > < / retorna > 
  Tarefa assíncrona pública OnActionExecutionAsync (contexto ActionExecutingContext,
 ActionExecutionDelegate next)
     {

         string firstName = context.HttpContext.User.FindFirst (ClaimTypes.GivenName) .Value;
         string lastName = context.HttpContext.User.FindFirst (ClaimTypes.NameIdentifier) ​​.Value;
         string emailAddress = context.HttpContext.User.FindFirst (ClaimTypes.Email) .Value;
         string companyName = context.HttpContext.User.FindFirst (ClaimTypes.Name) .Value
         int userId = int .Parse (context.HttpContext.User.FindFirst (ClaimTypes.PrimarySid) .Value);

         int accountId = int .Parse (context.HttpContext.User.FindFirst (
                                   ClaimTypes.PrimaryGroupSid) .Value);

         token de string = TokenManagement.CreateToken (userId, 
 primeiro_nome, 
 último_nome, 
 endereco_de_e-mail, 
 accountId, 
 Nome da empresa);

         SecurityModel securityModel = new SecurityModel ();
         securityModel.EmailAddress = emailAddress;
         securityModel.FirstName = firstName;
         securityModel.LastName = lastName;
         securityModel.UserId = userId;
         securityModel.AccountId = accountId;
         securityModel.Token = token;

         context.HttpContext.Items [ " SecurityModel" ] = securityModel;

         var resultContext = espera próximo ();

     }
 } 

Exemplo de Passo a Passo de Aplicação


Agora que temos tudo configurado para o ASP.NET Core 2.1, podemos começar a percorrer uma das transações de negócios do aplicativo de amostra. No aplicativo ERP de amostra, um processo de negócios completo de ponta a ponta consistiria no seguinte fluxo de trabalho:

Um produto é criado no microsserviço Gerenciamento de Estoque.

O produto é transmitido aos microsserviços Gerenciamento de Pedidos de Vendas e Gerenciamento de Pedidos de Compras por meio de mensagens.
Um pedido é criado no microsserviço Gerenciamento de Pedidos de Compras para pedir o produto ao fornecedor.
O pedido é transmitido para o microsserviço Gerenciamento de Estoque para receber o produto no depósito.
O produto é recebido no depósito e registrado no pedido no microsserviço Gerenciamento de Estoque e uma transação de recebimento de estoque é criada.
A transação de estoque recebido é transmitida ao microsserviço Gerenciamento de Pedidos de Compra para atualizar a quantidade recebida no pedido.
A transação de estoque recebido também é transmitida para o microsserviço Gerenciamento de Pedidos de Vendas, de modo que as ordens do cliente possam ser colocadas em relação ao produto disponível disponível.
Um pedido de venda é criado no microsserviço Gerenciamento de Pedidos de Vendas para o produto disponível e é transmitido ao microsserviço Gerenciamento de Estoque para que o produto no pedido de venda possa ser enviado ao cliente.
O microsserviço Gerenciamento de Estoque envia o produto no pedido de venda no microsserviço Gerenciamento de Estoque e cria uma transação de estoque para reduzir a quantidade disponível disponível no banco de dados de microsserviço Gerenciamento de Estoque.
A transação de estoque é transmitida ao microsserviço Gerenciamento de Pedidos de Vendas para atualizar a quantidade expedida no pedido de venda.
Envio de Produto
Para este artigo, percorreremos o processo de envio do produto em um pedido de venda para um cliente. A apresentação abordará os principais pontos de interesse da API da Web .NET Core 2.1 e do .NET Core 2.1 Message Queuing Services de backend e sua interação com o RabbitMQ.

O fluxo de trabalho de backend entre a API da Web e os serviços de enfileiramento de mensagens será o seguinte:

Confirme uma transação de envio para o banco de dados Gerenciamento de Inventário na API da Web.
Enviar uma mensagem SignalR para o Serviço de Enfileiramento de Mensagens do Gerenciamento de Inventário da API da Web
Após o recebimento de uma mensagem SignalR, o Serviço de Enfileiramento de Mensagens do Gerenciamento de Inventário lerá as transações de envio pendentes do banco de dados Gerenciamento de Estoque
O Serviço de Enfileiramento de Mensagens do Gerenciamento de Inventário enviará mensagens de remessa para a bolsa de Inventário de Estoque do RabbitMQ
A troca do RabbitMQ Inventory Shipped encaminhará as mensagens de remessa para a fila de mensagens da ordem de vendas RabbitMQ e para a fila de mensagens RabbitMQ Logging
O Serviço de Enfileiramento de Mensagens do Pedido de Vendas ouvirá mensagens de entrada e enviará a mensagem para uma tabela de fila de transações de entrada no banco de dados Gerenciamento de Pedidos de Vendas
O Serviço de Enfileiramento de Mensagens do Pedido de Vendas enviará uma confirmação ao RabbitMQ para excluir a mensagem da fila de mensagens do Pedido de Vendas.
O Serviço de Enfileiramento de Mensagens do Pedido de Vendas processará as mensagens de entrada no banco de dados Gerenciamento de Pedidos de Vendas e atualizará os itens de linha do pedido de vendas com a quantidade expedida.
O Serviço de Enfileiramento de Mensagens de Logging enviará uma mensagem de confirmação para a fila de Gerenciamento de Inventário.
O Serviço de Enfileiramento de Mensagens do Gerenciamento de Inventário arquivará as transações de saída para uma tabela de histórico de transações de saída no banco de dados Gerenciamento de Inventário.
No aplicativo de amostra, o envio de produtos requer o registro no aplicativo de front-end Angular, o acesso ao módulo Gerenciamento de Estoque e a localização do pedido de vendas, levantando os detalhes do pedido e inserindo quantidades de remessa nos itens de linha da ordem de vendas.

Ao inserir uma quantidade enviada em um item de linha e ao salvar, você acionará a execução do método de ação do controlador UpdateSalesOrderDetail abaixo na API da Web Gerenciamento de Estoque.

Assinatura Assíncrona - Processamento Assíncrono
O método de ação do controlador UpdateSalesOrderDetail na API da Web Gerenciamento de Inventário será executado de forma assíncrona. A criação de métodos de ação de controlador de API da Web assíncrona melhora drasticamente o desempenho do servidor, permitindo um aumento no número de clientes simultâneos que o servidor pode manipular. Isso é conseguido porque os métodos de ação do controlador assíncrono liberam os threads do servidor mais rapidamente retornando os threads de volta ao pool de threads disponíveis enquanto o método aguarda em outros processos assíncronos para serem concluídos.

O ASP.NET Core 2.1 permite que os controladores de API da Web e os métodos de ação sejam executados de forma assíncrona usando as palavras-chave async que aguardam . Todos os métodos de ação do controlador no aplicativo de amostra usarão a palavra - chave async na assinatura do método. Todos os métodos de ação do controlador também retornarão uma tarefa contendo IActionResult . 

O método de ação do controlador UpdateSalesOrderDetail também chama o serviço de negócios Gerenciamento de Inventário usando uma palavra-chave await . Todos os métodos de serviço de negócios Gerenciamento de Inventário implementam o padrão async / await até a camada de serviço de acesso a dados, em que o Entity Framework Core executará as instruções LINQ de forma assíncrona.

Para implementar adequadamente o processamento assíncrono, cada camada do aplicativo deve implementar a funcionalidade de espera assíncrona durante todo o processo.

Segurança, Objeto de Transformação de Dados e Modelos de Resposta
Antes da execução do método de ação do controlador UpdateSalesOrderDetail , o filtro de ação de segurança executado e as informações de declaração do token Web JSON foram extraídas para preencher um objeto SecurityModel que foi anexado ao HttpContext .   O método de ação do controlador referencia esse objeto por meio do HttpContext e transmite o ID da conta do usuário para o serviço de negócios Gerenciamento de Inventário. Usar informações do token da Web JSON é uma boa maneira de proteger os dados do seu aplicativo.

The UpdateSalesOrderDetail O método de ação do controlador usará um Objeto de Transformação de Dados (DTO) do pedido de vendas. Um DTO é um padrão de design que encapsula dados e é usado para transferir dados entre subsistemas de aplicativos de software. No aplicativo de amostra, Um DTO é intermediário entre os modelos de visualização de front-end e os modelos de entidade de banco de dados de backend.

Finalmente, o método de ação do controlador UpdateSalesOrderDetail retornará um objeto ResponseModel de volta ao cliente junto com uma resposta HTTP com um código de status HTTP de 200 (OK) se a transação foi bem-sucedida. Se a transação falhar, um objeto ResponseModel será retornado com um código de status HTTP 401 (Bad Request).

Serviço de negócios de gerenciamento de estoque
Quando o método de ação do controlador solicita o método UpdateSalesOrderDetail no serviço de negócios Gerenciamento de Inventário, o seguinte será executado no método de serviço comercial enquanto estiver suportando e executando como uma tarefa assíncrona:

Valide que a quantidade enviada não é igual a zero
Comece uma transação de banco de dados serializável
Atualizar o item de linha de pedido de vendas com a quantidade enviada
Adquira um bloqueio de linha de atualização exclusivo na linha do produto que está sendo atualizado
Atualize a linha do produto para reduzir a quantidade em mãos pela quantidade enviada
Criar um registro de transação de estoque para a quantidade enviada
Criar um registro de fila de saída com uma sequência JSON serializada a ser usada como a carga útil de uma mensagem da fila de mensagens
Confirme a transação do banco de dados na execução bem-sucedida


  /// < resumo > 
  /// Atualizar detalhe do pedido de venda 
  /// < / summary > 
  /// < param    name = "salesOrderDetailDataTransformation" > < / param > 
  /// < retorna > < / retorna > 
  tarefa assíncrona pública <ResponseModel <SalesOrderDetailDataTransformation >> UpdateSalesOrderDetail (
 SalesOrderDetailDataTransformation salesOrderDetailDataTransformation)
 {

     ResponseModel <SalesOrderDetailDataTransformation> returnResponse = 
 new ResponseModel <SalesOrderDetailDataTransformation> ();

     SalesOrderDetail salesOrderDetail = new SalesOrderDetail ();

     try
     {
         int accountId = salesOrderDetailDataTransformation.AccountId;
         int salesOrderId = salesOrderDetailDataTransformation.SalesOrderId;
         int salesOrderDetailId = salesOrderDetailDataTransformation.SalesOrderDetailId;

         // 
         // Validar Quantidade Enviada
         // 

         if (salesOrderDetailDataTransformation.CurrentShippedQuantity == 0 )
         {
             returnResponse.ReturnMessage.Add ( " Invalid Shipped Quantity" );
             returnResponse.ReturnStatus = false ;

             return returnResponse;
         }

         // 
         // Inicia uma transação serializável
         // 

         _inventoryManagementDataService.OpenConnection (  
                                         _connectionStrings.PrimaryDatabaseConnectionString);

         _inventoryManagementDataService.BeginTransaction (( int ) IsolationLevel.Serializable);

         // 
         // Obter cabeçalho do pedido de venda
         // 

         SalesOrder salesOrder = aguardar _inventoryManagementDataService
 .GetSalesOrderHeader (accountId, salesOrderId);

         if (salesOrder == null )
         {
             _inventoryManagementDataService.RollbackTransaction ();

             returnResponse.ReturnMessage.Add ( " Pedido de venda não encontrado" );
             returnResponse.ReturnStatus = false ;

             return returnResponse;
         }

         // 
         // Obter detalhes do pedido de venda
         // 

         salesOrderDetail = aguardar _inventoryManagementDataService
 .GetSalesOrderDetailForUpdate (salesOrderDetailId);

         if (salesOrderDetail == nulo )
         {
             _inventoryManagementDataService.RollbackTransaction ();

             returnResponse.ReturnMessage.Add ( " Detalhe do Pedido de Vendas não encontrado" );
             returnResponse.ReturnStatus = false ;

             return returnResponse;
         }

         // 
         // Atualizar quantidade expedida da ordem do cliente
         // 

         salesOrderDetail.ShippedQuantity = salesOrderDetail.ShippedQuantity + 
 salesOrderDetailDataTransformation.CurrentShippedQuantity;

         await _inventoryManagementDataService.UpdateSalesOrderDetail (salesOrderDetail);

         // 
         // Obter registro do produto com um bloqueio de atualização exclusivo
         // 

         Produto produto = aguardar _inventoryManagementDataService
 .GetProductInformationForUpdate (salesOrderDetail.ProductId);

         if (product == null )
         {
             _inventoryManagementDataService.RollbackTransaction ();

             returnResponse.ReturnMessage.Add ( " Produto não encontrado" );
             returnResponse.ReturnStatus = false ;

             return returnResponse;
         }

         // 
         // Reduzir a quantidade de produtos OnHand pela quantidade enviada
         // 

         product.OnHandQuantity = product.OnHandQuantity - 
 salesOrderDetailDataTransformation.CurrentShippedQuantity;

         aguardar _inventoryManagementDataService.UpdateProduct (produto);

         // 
         // Criar registro de transação de estoque
         // 

         InventoryTransaction inventoryTransaction = novo InventoryTransaction ();
         inventoryTransaction.EntityId = salesOrderDetail.SalesOrderDetailId;
         inventoryTransaction.MasterEntityId = salesOrderDetail.MasterSalesOrderDetailId;
         inventoryTransaction.ProductId = salesOrderDetail.ProductId;
         inventoryTransaction.UnitCost = product.AverageCost;
         inventoryTransaction.Quantity = salesOrderDetailDataTransformation.CurrentShippedQuantity;
         inventoryTransaction.TransactionDate = DateTime.UtcNow;

         await _inventoryManagementDataService.CreateInventoryTransaction (inventoryTransaction);

         // 
         // Cria um registro Fila de transações e cria uma carga útil da transação de estoque
         // 

         TransactionQueueOutbound transactionQueue = new TransactionQueueOutbound ();
         transactionQueue.Payload = GenerateInventoryTransactionPayload (inventoryTransaction);
         transactionQueue.TransactionCode = TransactionQueueTypes.InventoryShipped;
         transactionQueue.ExchangeName = MessageQueueExchanges.InventoryManagement;

         await _inventoryManagementDataService.CreateOutboundTransactionQueue (transactionQueue);

         aguardar _inventoryManagementDataService.UpdateDatabase ();

         // 
         // Commit Transaction
         // 

         _inventoryManagementDataService.CommitTransaction ();

         returnResponse.ReturnStatus = true ;

     }
     catch (exception ex)
     {
        _inventoryManagementDataService.RollbackTransaction ();
        returnResponse.ReturnStatus = false ;
        returnResponse.ReturnMessage.Add (ex.Message);
     }
     finalmente
     {
        _inventoryManagementDataService.CloseConnection ();
     }

     returnResponse.Entity = salesOrderDetailDataTransformation;

     return returnResponse;

 } 


Níveis de Isolamento - Transações Serializáveis
As transações do banco de dados especificam um nível de isolamento que define o grau em que uma transação deve ser isolada das modificações de dados feitas por outras transações. Os níveis de isolamento são descritos em termos de quais efeitos colaterais de simultaneidade, como leituras sujas ou leituras fantasmas, são permitidos.

O padrão SQL define quatro níveis de isolamento:

Read Uncommitted - Read Uncommitted é o nível de isolamento mais baixo. Nesse nível, uma transação pode ler alterações ainda não confirmadas feitas por outras transações, permitindo assim leituras sujas. Nesse nível, as transações não são isoladas umas das outras.
Read Committed - Este nível de isolamento garante que qualquer leitura de dados seja confirmada no momento em que é lida. Assim, não permite leituras sujas. A transação contém um bloqueio de leitura ou gravação na linha atual e, portanto, impede que outras transações leiam, atualizem ou excluam.
Leitura Repetível - Este é o nível de isolamento mais restritivo. A transação contém bloqueios de leitura em todas as linhas às quais faz referência e grava bloqueios em todas as linhas que insere, atualiza ou exclui. Como outras transações não podem ler, atualizar ou excluir essas linhas, conseqüentemente evita leituras não repetitivas.
Serializable - Este é o nível mais alto de isolamento. Uma execução serializável é garantida como serializável. A execução serializável é definida como uma execução de operações nas quais transações simultâneas executadas parecem estar em execução serial.
Por padrão, o Entity Framework Core usa um nível de isolamento de Read Committed . Como o aplicativo ERP de amostra pode ser usado por centenas de usuários simultaneamente atualizando as quantidades de produtos e estoque, há uma boa chance de mais de um usuário solicitar uma atualização nas mesmas linhas da tabela de banco de dados simultaneamente. Para garantir a integridade dos dados e evitar atualizações fantasmas e perda de dados, o método UpdateSalesOrderDetail iniciará uma transação serializável . O uso de uma transação serializável garantirá que as atualizações nas mesmas linhas do produto serão feitas em uma ordem sequencial na qual cada transação SQL será executada até a conclusão antes do início da próxima transação SQL.

  // 
 // Inicia uma transação serializável
 // 

 _inventoryManagementDataService.OpenConnection (_connectionStrings.PrimaryDatabaseConnectionString);
 _inventoryManagementDataService.BeginTransaction (( int ) IsolationLevel.Serializable); 
UPDLOCK SQL Hints e Entity Framework Core 2.1
Como se constata, a simples criação de uma transação serializável não é suficiente para garantir a integridade dos dados enquanto várias atualizações simultâneas estão sendo executadas nas mesmas linhas da tabela do banco de dados. 

Além disso, você precisa adquirir um bloqueio de atualização no nível de linha ao selecionar uma linha a ser atualizada. Aplicar a dica UPDLOCK do SQL Server à sua instrução SELECT fará isso para você. A dica UPDLOCK especifica que os bloqueios de atualização devem ser mantidos até que a transação seja concluída.

Uma das coisas legais com a versão mais recente do Entity Framework Core é que agora você pode substituir a instrução SELECT que o Entity Framework Core normalmente criaria. O Entity Framework Core permite que você desça para consultas SQL brutas ao trabalhar com um banco de dados relacional.

Isso pode ser útil se a consulta que você deseja executar não puder ser expressa usando o LINQ. Isso é útil nesse caso porque podemos criar uma instrução SQL com uma dica UPDLOCK e usar o método Entity Framework Core FromSQL para executar a instrução SQL com um bloqueio de atualização no nível de linha.

Como acontece com qualquer API que aceite SQL, é importante parametrizar qualquer entrada do usuário para proteger contra um ataque de injeção de SQL. O Entity Framework Core também oferece suporte a consultas parametrizadas. Você pode incluir espaços reservados de parâmetro na cadeia de consulta SQL e, em seguida, fornecer valores de parâmetro como argumentos adicionais. Qualquer valor de parâmetro fornecido será automaticamente convertido em um objeto DbParameter . No método GetProductInformationUpdate do serviço de dados Gerenciamento de Inventário, o ID do produto está sendo fornecido como um argumento parametrizado e a linha selecionada é retornada ao serviço de negócios Gerenciamento de Inventário enquanto o SQL Server mantém um bloqueio nessa linha.

Hide   Copy Code
  /// < summary > 
  /// Obter informações do produto para atualização com bloqueio de linha exclusivo 
  /// < / summary > 
  /// < param    name = "productId" > < / param > 
  /// < return > < / return > 
  Tarefa assíncrona pública <Product> GetProductInformationForUpdate ( int productId)
 {
     string sqlStatement = " SELECT * DE PRODUTOS COM (UPDLOCK) WHERE PRODUCTID = @ProductId" ;

     DbParameter productIdParameter = new SqlParameter ( " ProductId" , productId);

     Produto produto = aguarda dbConnection.Products.FromSql (sqlStatement, 
 productIdParameter) .FirstOrDefaultAsync ();
     produto de retorno ;
 } 

Tabelas de transações da fila de mensagens
Como decisão de projeto, eu queria que cada um dos microsserviços fosse independente e não cruzasse limites ou fizesse chamadas remotas para outros microsserviços. Como na maioria das decisões de arquitetura, há um preço para entrada. Nesse caso, os dados devem ser compartilhados entre microsserviços. 

Para suportar o isolamento de microsserviço, o preço da entrada está duplicando as informações do banco de dados em mais de um microsserviço. Por exemplo, as informações do produto são criadas e mantidas no microsserviço Gerenciamento de Estoque. O microsserviço Gerenciamento de Pedidos de Compra e o microsserviço Gerenciamento de Pedidos de Vendas precisam de informações sobre o produto para permitir que os gerentes de produtos solicitem produtos de fornecedores e permitam que os clientes coloquem pedidos de vendas em estoque disponível. Tabelas de produtos e dados devem existir em cada um desses microsserviços.

É aí que o enfileiramento de mensagens entra em jogo, onde as informações podem ser transmitidas e compartilhadas para esses microsserviços em tempo real. A estrutura da tabela Product pode e será diferente entre microsserviços. Por exemplo, a tabela Product no banco de dados Inventory Management conterá todas as informações de um produto, mas nem o banco de dados Purchase Order Management nem o banco de dados Sales Order Management precisarão acompanhar coisas como a posição do produto e outras informações do warehouse .

Como parte dessa decisão de design, eu queria criar mensagens de fila de mensagens e cargas úteis que pudessem participar e serem confirmadas em uma transação de negócios do banco de dados antes que quaisquer mensagens fossem enviadas para o RabbitMQ. Isso garantirá que as mensagens nunca sejam perdidas e que possam ser registradas e reenviadas, se necessário.

Para cada microsserviço, as quatro tabelas a seguir foram criadas em cada banco de dados de microsserviço dedicado para processamento de mensagens de fila de mensagens e registro de suas atividades.

TransactionQueueInbound - contém informações de carga útil da fila de mensagens para mensagens de entrada prontas para serem processadas
TransactionQueueInboundHistory - contém mensagens de fila de mensagens de entrada arquivadas, pois são reconhecidas como completamente processadas.
TransactionQueueOutbound - contém informações de carga útil da fila de mensagens para mensagens de saída prontas para serem processadas e enviadas
TransactionQueueOutboundHistory - contém mensagens de fila de mensagens de saída arquivadas, pois elas são reconhecidas como completamente processadas
Criando uma Carga Útil da Mensagem da Fila de Mensagens
Uma das partes de uma mensagem da fila de mensagens é sua carga útil . A carga útil é os dados que você deseja transmitir. Para o aplicativo de amostra, as informações de carga útil serão salvas na tabela TransactionOutboundQueue para o envio de informações de carga útil da fila de mensagens. No método UpdateSalesOrderDetail do serviço de negócios Gerenciamento de Inventário, uma transação de estoque foi confirmada no banco de dados. Para fins de carga útil da fila de mensagens, a transação de inventário será serializada para uma estrutura JSON e salva como uma sequência na tabela TransactionOutboundQueue que será recuperada posteriormente e incluído na carga útil da mensagem da fila de mensagens.


  /// < summary > 
  /// Gerar payload de transação de estoque 
  /// < / summary > 
  /// < param    name = "inventoryTransaction" > < / param > 
  /// < retorna > < / retorna > 
  private string GenerateInventoryTransactionPayload (InventoryTransaction inventoryTransaction)
 {
     InventoryTransactionPayload inventoryTransactionPayload = novo InventoryTransactionPayload ();

     inventoryTransactionPayload.ProductId = inventoryTransaction.ProductId;
     inventoryTransactionPayload.Quantity = inventoryTransaction.Quantity;
     inventoryTransactionPayload.UnitCost = inventoryTransaction.UnitCost;
     inventoryTransactionPayload.EntityId = inventoryTransaction.EntityId;
     inventoryTransactionPayload.MasterEntityId = inventoryTransaction.MasterEntityId;
     inventoryTransactionPayload.TransactionDate = inventoryTransaction.TransactionDate;

     var payload = SerializationFunction <InventoryTransactionPayload>
 .ReturnStringFromObject (inventoryTransactionPayload);

     payload de retorno ;

 } 


Melhores Práticas do RabbitMQ
Neste ponto do processo, temos uma transação de inventário enviada para o banco de dados de Gerenciamento de Estoque, mas ainda precisamos informar ao microsserviço do Gerenciamento de Pedidos de Vendas que um pedido foi enviado. O pedido de venda foi atualizado no banco de dados Gerenciamento de Estoque, mas o pedido de venda também precisa ser atualizado no banco de dados Gerenciamento de Pedidos de Vendas.

Antes de prosseguir e implementar o RabbitMQ para enviar uma mensagem do microsserviço Gerenciamento de Estoque para o microsserviço Gerenciamento de Pedidos de Vendas, eu queria aprender mais sobre as melhores práticas do RabbitMQ.

Alguns aplicativos exigem uma taxa de transferência realmente alta, enquanto outros aplicativos executam tarefas em lote que podem ser atrasadas por algum tempo. O objetivo ao projetar seu sistema deve ser maximizar uma combinação de desempenho e disponibilidade que faça sentido para sua aplicação específica. Decisões ou erros de design de arquitetura inadequados podem danificar ou afetar sua taxa de transferência. 

As seguintes práticas recomendadas do RabbitMQ estão documentadas na internet:

Conexões e Canais - Cada conexão do RabbitMQ usa cerca de 100 KB de RAM (e ainda mais, se o TLS for usado). Milhares de conexões podem ser um fardo pesado em um servidor RabbitMQ. No pior dos casos, o servidor pode falhar devido a falta de memória. O protocolo AMQP possui um mecanismo chamado canais que “multiplexa” uma única conexão TCP. É recomendável que cada processo crie apenas uma conexão TCP e use vários canais nessa conexão para diferentes threads. Conexões também devem ser de longa duração. O processo de handshake para uma conexão AMQP é bastante complicado e requer pelo menos 7 pacotes TCP (mais se o TLS for usado).
Não compartilhe canais entre encadeamentos - Você também deve garantir que não compartilhe canais entre encadeamentos, pois a maioria dos clientes não cria canais seguros para encadeamentos, pois isso teria um efeito negativo no desempenho.
Não abra e feche conexões ou canais repetidamente - Tenha conexões de longa duração, se possível, e use canais para cada tarefa. O processo de handshake para uma conexão AMQP é bastante complexo. Os canais podem ser abertos e fechados com mais frequência, se necessário, mas os canais também devem ser de longa duração, se possível, por exemplo, reutilizando o mesmo canal por thread para publicação. Não abra um canal sempre que estiver publicando. Se você não puder ter conexões de longa duração, certifique-se de fechar a conexão normalmente.
Conexões separadas para o publicador e o consumidor - Crie conexões separadas para publicar e consumir mensagens para obter alto rendimento. O RabbitMQ pode aplicar pressão de retorno na conexão TCP quando o editor está enviando muitas mensagens para o servidor. Se você consumir na mesma conexão TCP, o servidor poderá não receber as confirmações de mensagem do cliente. Assim, o desempenho de consumo também será afetado. E com menor velocidade de consumo, o servidor ficará sobrecarregado.
Escalabilidade do ASP.NET Core 2.1
Lendo em detalhes as melhores práticas do RabbitMQ me fez acreditar que não era uma ótima idéia incorporar e implementar o RabbitMQ diretamente no aplicativo da API da Web.

A memória e os recursos do servidor da Web devem ser considerados recursos limitados. Os aplicativos ASP.NET Core Web API foram desenvolvidos para serem aplicativos sem estado, com threads que são constantemente criados e destruídos por solicitação da Web, liberando memória e aumentando a escalabilidade do aplicativo; segurar os recursos aumenta a utilização da memória do servidor à medida que a base de usuários aumenta.

Conforme indicado em suas melhores práticas e recomendações, as conexões do RabbitMQ precisam ser implementadas sem abrir e fechar conexões repetidamente. Uma conexão separada deve ser criada para enviar e consumir mensagens, o que significa que você precisaria, no mínimo, criar dois encadeamentos singleton separados para toda a vida no aplicativo da API da Web. 

Criar vários segmentos singleton parece um antipadrão para um aplicativo stateless ASP.NET Core Web API. Um objeto de classe com uma vida útil singleton também precisa ser gerenciado para segurança de thread. Não manipulado corretamente poderia criar um bug de condição de corrida no aplicativo da API da Web. Um bug de condição de corrida ocorre quando dois ou mais segmentos atingem um determinado bloco de código ao mesmo tempo que produz o objeto e o estado de propriedade corrompidos. 

Evitar uma condição de corrida exige que um bloco de código seja bloqueado para que apenas um thread por vez possa executar o bloco de código de uma só vez. Bloquear blocos de código em um aplicativo da API da Web parece criar um gargalo e reduzir a escalabilidade do aplicativo quando você tem centenas de usuários simultâneos acessando seu aplicativo.

Os méritos da criação de um serviço de enfileiramento de mensagens
Para evitar a criação e gerenciamento de objetos singleton lifetime no aplicativo API da Web, decidi criar um aplicativo de console .NET Core 2.1 multi-threaded separado atuando como um serviço de enfileiramento de mensagens para cada microsserviço que gerenciará e manipulará todas as conexões, canais RabbitMQ e processamento de mensagens.

Esses aplicativos de console executarão vários encadeamentos com cada encadeamento em execução em um intervalo predefinido (5 ou 15 minutos) com cada encadeamento interagindo com o RabbitMQ e o SQL-Server.

A criação de serviços de enfileiramento de mensagens tem muitos méritos e vantagens sobre a integração do processamento da fila de mensagens em seu aplicativo da API da Web, pois eles podem fornecer o seguinte:

É possível implementar um serviço de enfileiramento de mensagens em um ou mais servidores de aplicativos separados e descarregar o processamento de mensagens da fila de mensagens e não consumir recursos do servidor da web, melhorando assim o rendimento da API da Web e, finalmente, melhor o tempo de resposta do aplicativo da web.
Há muitos pontos de falha em um fluxo de trabalho de microsserviços. Por exemplo, o que acontece quando você tem um aplicativo on-line e o usuário pressiona o botão salvar e as alterações são confirmadas no banco de dados e, imediatamente após o commit, você tenta enviar uma mensagem para uma fila de mensagens, mas o intermediário está inativo. Como se recuperar disso? Um design melhor incluiria a confirmação da mensagem no banco de dados com o restante da transação comercial e a inclusão de um serviço de enfileiramento de mensagens na próxima etapa do processo.
Um serviço de enfileiramento de mensagens pode ser projetado com funcionalidades de repetição e recuperação que podem manipular adequadamente pontos de falha (como quando o intermediário de mensagens está inativo) sem afetar o usuário final.

A implementação de serviços de enfileiramento de mensagens implantados em um servidor separado nem sempre precisa estar disponível mesmo quando você tem usuários online. O gerenciamento de conexões e canais de memória de servidor e de enfileiramento de mensagens pode inicialmente ser um desafio à medida que você aprende a ajustar e configurar adequadamente o intermediário de mensagens ao longo do tempo. Ser capaz de reiniciar um servidor de produção e corrigir problemas do servidor fornece muita flexibilidade e levará a uma melhor disponibilidade do aplicativo mais rapidamente a longo prazo.
Implementando o ASP.NET Core 2.1 SignalR
Como bom ter, eu queria enviar mensagens em tempo real. Então, eu precisava de uma maneira de enviar uma mensagem para o serviço de enfileiramento de mensagens (aplicativo de console) para ativá-la para processar mensagens, caso estivesse ociosa entre os intervalos. Isso me levou ao ASP.NET Core 2.1 SignalR.

O ASP.NET Core SignalR é uma biblioteca de código aberto que simplifica a adição de funcionalidades da Web em tempo real aos aplicativos. A funcionalidade da Web em tempo real permite que o código do lado do servidor envie instantaneamente conteúdo para os clientes. O SignalR é mais usado para interagir com clientes JavaScript. Nesse caso, o cliente é um aplicativo de console.

SignalR usa hubs para se comunicar entre clientes e servidores. Um hub é um pipeline de alto nível que permite que um cliente e um servidor chamem métodos um ao outro. SignalR lida com o despacho através dos limites da máquina automaticamente, permitindo que os clientes chamem métodos no servidor e vice-versa.

Para criar o Hub, basta adicionar uma classe que herda do Microsoft.AspNetCore.SignalR.Hub e definir métodos dentro da classe Hub que podem ser executados pelos clientes. Como o aplicativo da API da Web Gerenciamento de Inventário só usará o SignalR para enviar mensagens, a classe MessageQueueHub não terá nenhum método definido.


  namespace SeuNameSpace.InventoryManagement.WebApi.SignalRHub
 {
 classe pública MessageQueueHub: Hub
 {

 }
 } 
No ASP.NET Core SignalR, você pode acessar uma instância do IHubContext via injeção de dependência. Uma instância do IHubContext é configurada na classe de inicialização e é injetada no controlador, e a instância pode ser usada para enviar mensagens aos clientes. No método de ação UpdateSalesOrderDetail , a linha a seguir é executada depois que o serviço de negócios Gerenciamento de Inventário confirmou com êxito a transação enviada pelo estoque. A instrução Clients.All.SendAynsc enviará uma mensagem para todos os clientes que estiverem ouvindo os eventos que ocorrem na URL " https: // localhost: 44340 / MessageQueueHub ". No caso da API da Web Gerenciamento de Inventário, somente o Serviço de Enfileiramento de Mensagens do Gerenciamento de Inventário estará atendendo a essa URL.


  await _messageQueueContext.Clients.All.SendAsync (MessageQueueEndpoints.InventoryQueue, string .Empty); 

Ouvindo mensagens do SignalR do ASP.NET Core
Para escutar as mensagens do ASP.NET Core SignalR, o Serviço de Enfileiramento de Mensagens do Gerenciamento de Inventário implementa o pacote Microsoft.AspNetCore.SignalR.Client . A biblioteca cliente ASP.NET Core SignalR .NET permite a comunicação com hubs SignalR de aplicativos .NET.

O serviço de enfileiramento de mensagens iniciará tarefas de encadeamento separadas para enviar, receber e processar mensagens da fila de mensagens. No início do encadeamento de tarefas SendMessages , uma conexão com SignalR é estabelecida com base na URL SignalR da Inventory Management Web API de " https: // localhost: 44340 / MessageQueueHub ".

Caso o hub não esteja ativo e em execução ao tentar se conectar a ele, a lógica de reconexão foi adicionada para tentar novamente a conexão. Uma vez conectado ao hub, o serviço de enfileiramento de mensagens escuta eventos On e, em cada evento, o serviço de enfileiramento chamará o método GetMessgaesInQueue para recuperar mensagens e enviá-las para o RabbitMQ.


  /// < summary > 
  /// Iniciar o intervalo do processo 
  /// < / summary > 
  /// < param    name = "cancellationToken" > < / param > 
  /// < retorna > < / retorna > 
  public Task StartAsync (CancellationToken cancellationToken)
 {

 StartSignalRConnection ();

 _timer = new Timer (GetMessagesInQueue, null , TimeSpan.Zero,
 TimeSpan.FromSeconds (_appConfig.SendingIntervalSeconds));

 return Task.CompletedTask;
 }

 /// < summary > 
  /// Iniciar conexão SignalR 
  /// < / summary > 
  async privado void StartSignalRConnection ()
 {
     if ( cadeia de caracteres .IsNullOrEmpty (_appConfig.SignalRHubUrl))
     {
         retorno ;
     }

     string url = _appConfig.SignalRHubUrl;  /// "https: // localhost: 44340 / MessageQueueHub", 

     // 
 // Build Hub Connection
 // 

     Boolean buildHubConnection = false ;
     while (buildHubConnection == false )
     {
         experimentar
         {
             _signalRHubConnection = new HubConnectionBuilder (). WithUrl (url) .Build ();
             buildHubConnection = true ;
         }
         pegar (exceção ex)
         {
             Console.WriteLine (ex.Message);
             aguarda Task.Delay ( 5000 );
         }

     }
       
 // 
 // Ouça mensagens SignalR
 //       

     _signalRHubConnection.On <string> (_ signalRQueue, (message) = >
     {
         isso .GetMessagesInQueue ( null );

     });

 // 
 // Ouça o evento fechado de conexão do hub
 // 

     _signalRHubConnection.Closed + = assíncrono (erro) = >
     {
         Console.WriteLine ( " Conexão SignalR Fechada" );
         aguardar Task.Delay ( 10000 );
         aguardar _signalRHubConnection.StartAsync ();
         Console.WriteLine ( " Restart SignalR" );
     };

 // 
 // Iniciar conexão do hub
 // 

     conectado = falso ;
     while (connected == false )
     {
          try
          {
                await _signalRHubConnection.StartAsync ();
                connected = true ;

         }
         catch (exceção ex)
         {
               await Task.Delay ( 10000 );
         }

     }
        
 } 


Configurando o Serviço de Enfileiramento de Mensagens do Gerenciamento de Inventário
Quando você cria um aplicativo de console usando o .NET Core, você notará que um exe não será criado quando você criar o aplicativo. Por padrão, o .NET Core gerará uma dll que é construída como um aplicativo portátil que não gera um exe. Eles são executados pelo tempo de execução compartilhado do .NET Core. Você pode apenas executar o aplicativo executando o comando dotnet run . Mas, se você realmente deseja gerar o exe, basta executar o comando abaixo:

Publicação do dotnet -c Debug -r win10-x64 ou publicação do dotnet -c Release -r win10-x64

Isso criará um aplicativo de console autônomo semelhante aos aplicativos de console .NET atuais. Isso nos permite executar o aplicativo sem ter que ter o tempo de execução do .NET Core na máquina de destino.

Começando com o C # versão 7.1, você pode criar aplicativos de console com um ponto de entrada estático como uma tarefa assíncrona, permitindo que você crie um aplicativo de console multiencadeado. Além disso, o .NET Core 2.1 vem com um novo conjunto de recursos para simplificar a criação de serviços baseados em console. Esses novos recursos incluem IHost e HostBuilder .

Aplicativos .NET Core 2.1 configuram e iniciam um host . O host é responsável pelo início da aplicação e pelo gerenciamento da vida útil. Com o .NET Core HostBuilder , as tarefas em segundo plano podem ser implementadas como serviços hospedados . Um serviço hospedado é uma classe com lógica de tarefa em segundo plano que implementa a interface IHostedService . Para o Serviço de Enfileiramento de Mensagens do Gerenciamento de Inventário, são criadas três tarefas em segundo plano que serão executadas em um cronômetro; uma para enviar mensagens, uma para receber mensagens e outra para processar mensagens.

No método Main do aplicativo de console, você pode começar criando um HostBuilder e, em seguida, usar métodos de extensão para registrar serviços com injeção de dependência, ler informações de configuração e configurar o log que você precisa para seu aplicativo. Para o aplicativo do console de enfileiramento de mensagens, cada tarefa em segundo plano é registrada como um serviço com uma duração transitória usando o método services.AddTransient .

  public async Task Main ( string [] args)
 {
     // 
     // obtém informações de configuração
     // 

     MessageQueueAppConfig messageQueueAppConfig = new MessageQueueAppConfig ();
     ConnectionStrings connectionStrings = new ConnectionStrings ();

     string environment = Environment.GetEnvironmentVariable ( " ASPNETCORE_ENVIRONMENT" );
     string jsonFile = $ " appsettings. {ambiente} .json" ;

     var configBuilder = new ConfigurationBuilder ()
         .SetBasePath (Directory.GetCurrentDirectory ())
         .AddJsonFile (jsonFile, opcional: true , reloadOnChange: true );

     Configuração de IConfigurationRoot = configBuilder.Build ();

     configuration.GetSection ( " MessageQueueAppConfig" ) .Bind (messageQueueAppConfig);
     configuration.GetSection ( " ConnectionStrings" ) .Bind (connectionStrings);

     // 
     // Enviando Mensagem
     // 

     IHostedService sendInventoryManagementMessages = new SendMessages ();

     // 
 // Receber Mensagens
 // 

     IHostedService receiveInventoryManagementMessages = new ReceiveMessages ();
   
 // 
     // Processamento de Mensagens
     //    

 IHostedService processMessages = new ProcessMessages ();

     var builder = new HostBuilder (). ConfigureAppConfiguration ((hostingContext, config) = > {})
         .ConfigureServices ((hostContext, services) = >
         {
             services.AddTransient <IHostedService> (provider = > processMessages);
         })
         .ConfigureServices ((hostContext, services) = >
         {
             services.AddTransient <IHostedService> (provider = > sendInventoryManagementMessages);
         })
         .ConfigureServices ((hostContext, services) = >
         {
             services.AddTransient <IHostedService> (provider = > receiveInventoryManagementMessages);
         })
         .ConfigureLogging ((hostingContext, logging) = >
         {
             logging.AddConfiguration (hostingContext.Configuration.GetSection ( " Logging" ));
             logging.AddConsole ();
         });

         await builder.RunConsoleAsync ();
 } 


Começando com o RabbitMQ
Para começar a usar o RabbitMQ, você deve fazer o download do servidor RabbitMQ e seguir as instruções de instalação, conforme detalhado em seu site em https://www.rabbitmq.com. As instruções de instalação também foram fornecidas no final deste artigo. Quando você executa o instalador do RabbitMQ para Windows, ele instala o RabbitMQ como um serviço do Windows e o inicia usando a configuração padrão.

O serviço será executado corretamente usando suas configurações padrão. Você pode personalizar o ambiente do RabbitMQ e alterar sua configuração quando necessário. O serviço RabbitMQ é iniciado automaticamente. Você pode parar / reinstalar / iniciar o serviço RabbitMQ no menu Iniciar. 

O RabbitMQ fornece uma ferramenta de gerenciamento e monitoramento de UI da Web para seu servidor RabbitMQ. A partir da interface de gerenciamento, você pode monitorar, criar, excluir e listar todas as suas trocas e filas. Você também pode monitorar as conexões e canais do servidor e monitorar o tamanho das filas e verificar as taxas de mensagens, etc.



Filas e trocas de RabbitMQ
Antes de começar a enviar e receber mensagens com o RabbitMQ, você precisa dar um mergulho profundo no RabbitMQ e entender alguns conceitos de AMQP e RabbitMQ. Alguns dos principais conceitos das mensagens do RabbitMQ incluem:

Trocas - Trocas são entidades AMQP onde as mensagens são enviadas. As trocas levam uma mensagem e encaminham para zero ou mais filas. O algoritmo de roteamento usado depende do tipo de troca e das regras de vinculação.
Filas - As filas no modelo AMQP são muito semelhantes às filas em outros sistemas de enfileiramento de mensagens e tarefas: armazenam mensagens que são consumidas pelos aplicativos. As filas compartilham algumas propriedades com trocas, mas também possuem algumas propriedades adicionais:
Ligações - Ligações mapeiam uma troca para uma fila. As ligações são regras de como as mensagens são roteadas de uma troca para uma ou mais filas.
Quando se trata de uma troca, existem quatro tipos de trocas no RabbitMQ:

Direct Exchange - Uma troca direta envia mensagens para filas com base na chave de roteamento de mensagens.
Fanout Exchange - Uma troca de fanout encaminha mensagens para todas as filas que estão vinculadas a ele e a chave de roteamento é ignorada.
Topic Exchange - As trocas de tópicos encaminham mensagens para uma ou muitas filas com base na correspondência entre uma chave de roteamento de mensagem e o padrão que foi usado para vincular uma fila a uma troca.
Troca de cabeçalhos - Uma troca de cabeçalhos é projetada para roteamento em vários atributos que são mais facilmente expressos como cabeçalhos de mensagens do que uma chave de roteamento.
Enviando Mensagens RabbitMQ Com um Exchange Fanout
Para o aplicativo de amostra, o envio de mensagens usando um Fanout Exchange pareceu gostar da melhor escolha. Por exemplo, ao criar um produto no microsserviço Gerenciamento de Estoque, as informações do produto precisam ser compartilhadas com o microsserviço Gerenciamento de Pedidos de Vendas e o microsserviço Gerenciamento de Pedidos de Compras.

Além disso, uma mensagem deve ser enviada para uma fila de registro para monitorar e confirmar a conclusão bem-sucedida do ciclo de vida completo de uma mensagem enviada, recebida e processada com êxito por todas as filas e microsserviços.

Observando o Serviço de Enfileiramento de Mensagens do Gerenciamento de Inventário, as seguintes trocas foram configuradas:


  // 
 // Inventory Received Transactions
 // 

 IMessageQueueConfiguration inventoryReceivedConfiguration = 
 new MessageQueueConfiguration (MessageQueueExchanges.InventoryReceived,
 messageQueueAppConfig, 
 sendingQueueConnection);

 inventoryReceivedConfiguration.AddQueue (MessageQueueEndpoints.SalesOrderQueue);
 inventoryReceivedConfiguration.AddQueue (MessageQueueEndpoints.PurchaseOrderQueue);
 inventoryReceivedConfiguration.AddQueue (MessageQueueEndpoints.LoggingQueue);

 inventoryReceivedConfiguration.InitializeOutboundMessageQueueing ();
 messageQueueConfigurations.Add (inventoryReceivedConfiguration);
            
 // 
 // Criação e atualizações de produtos
 // 
            
 IMessageQueueConfiguration productUpdatedConfiguration = 
 new MessageQueueConfiguration (MessageQueueExchanges.ProductUpdated, 
 messageQueueAppConfig, sendingQueueConnection);

 productUpdatedConfiguration.AddQueue (MessageQueueEndpoints.SalesOrderQueue);
 productUpdatedConfiguration.AddQueue (MessageQueueEndpoints.PurchaseOrderQueue);
 productUpdatedConfiguration.AddQueue (MessageQueueEndpoints.LoggingQueue);

 productUpdatedConfiguration.InitializeOutboundMessageQueueing ();
 messageQueueConfigurations.Add (productUpdatedConfiguration);
            
 // 
 // Transações enviadas de estoque
 // 

 IMessageQueueConfiguration inventoryShippedConfiguration = 
 new MessageQueueConfiguration (MessageQueueExchanges.InventoryShipped,
 messageQueueAppConfig, sendingQueueConnection);

 inventoryShippedConfiguration.AddQueue (MessageQueueEndpoints.SalesOrderQueue);
 inventoryShippedConfiguration.AddQueue (MessageQueueEndpoints.LoggingQueue);

 inventoryShippedConfiguration.InitializeOutboundMessageQueueing ();
 messageQueueConfigurations.Add (inventoryShippedConfiguration); 


Com o RabbitMQ, você precisará planejar uma estratégia para definir e projetar suas trocas e filas. Existem práticas recomendadas e padrões de design para projetar trocas e filas na Internet que você pode ler, mas para o aplicativo de amostra, a abordagem que eu tomei foi criar uma troca RabbitMQ separada para cada tipo de transação comercial.

Por exemplo, ao criar um produto no microsserviço Gerenciamento de Estoque, uma troca RabbitMQ dedicada foi criada apenas para rotear mensagens de criação de produto e atualização de produto.

Para atender aos requisitos do aplicativo de amostra, o tipo de troca de fanout roteará mensagens para todas as filas vinculadas a ele. No microsserviço Gerenciamento de Estoque, há três transações comerciais e, portanto, criei três trocas de RabbitMQ para enviar e rotear mensagens da seguinte maneira:

Criação de Produtos e Atualizações do Exchange - Envia mensagens para a Fila de Pedidos de Compras, a Fila de Pedidos de Vendas e a Fila de Logs
Inventory Received Exchange - Envia mensagens para a Fila de Pedidos de Compras, a Fila de Pedidos de Vendas e a Fila de Logs
Inventário remetido Exchange - envia mensagens para a fila de pedidos de vendas e a fila de registo
Outras trocas incluídas no aplicativo de amostra são:

Exchange enviado para pedido de compra - Envia mensagens para a fila de gerenciamento de estoque e a fila de registro
Exchange enviado para pedidos de vendas - Envia mensagens para a fila de gerenciamento de estoque e a fila de registro
Logging Exchange - Envia mensagens diretamente para a Fila de Logging
Enviando uma mensagem de envio de estoque
Para enviar mensagens de fila de mensagens no aplicativo de exemplo, foi criada uma classe SendMessages genérica que todos os serviços de enfileiramento de mensagens implementarão. A funcionalidade básica desta classe inclui:

Iniciar uma conexão SignalR
Executar em uma predefinição interna para recuperar mensagens na tabela TransactionQueueOutBound no SQL-Server
Listen for SignalR Em eventos e recuperar mensagens em tempo real na tabela TransactionQueueOutBound no SQL-Server.



Uma das minhas decisões de design para o enfileiramento de mensagens no aplicativo de amostra era certificar-se de que todas as transações de negócios fossem processadas sequencialmente à medida que as transações de negócios estivessem sendo confirmadas no banco de dados. Em um ambiente em que pode haver centenas de usuários simultâneos no sistema, o Serviço de enfileiramento de gerenciamento de inventário receberá várias solicitações de mensagens em tempo real simultaneamente e, talvez, afetando os mesmos dados. O objetivo do processamento sequencial de transações comerciais é garantir que todos os registros de transações estejam registrando transações comerciais na ordem correta em microsserviços e, em última instância, mantendo a integridade dos dados. 

Para garantir o processamento seqüencial de transações comerciais, o método SendQueueMessages implementa uma instrução de bloqueio para bloquear várias solicitações de tentar enviar mensagens ao mesmo tempo. A primeira solicitação até adquirirá um bloqueio de linha exclusivo do SQL Server e continuará a ler todas as transações pendentes na tabela TransactionQueueOutbound na ordem Id da transação sequencial e extrairá a carga útil da fila de mensagens para cada transação e uma mensagem para cada transação será enviada para a transação. RabbitMQ apropriado troca quando o método SendMessage é executado. Quando esse ciclo estiver concluído, a próxima solicitação de mensagem continuará processando o próximo lote de transações comerciais pendentes.

Criando uma conexão RabbitMQ

Para escrever código C # usando o RabbitMQ, você deve instalar a biblioteca .NET RabbitMQ.Client. O cliente .NET RabbitMQ é uma biblioteca de software livre e é uma implementação de uma biblioteca cliente AMQP para C # e outras linguagens .NET. A primeira coisa que você precisa fazer para enviar e receber mensagens com o RabbitMQ é criar uma conexão com o RabbitMQ. No modo de desenvolvimento, a conexão só precisa das seguintes propriedades definidas com os padrões de desenvolvimento como:

HostName = localhost 
UserName = guest 
Password = convidado

Para o aplicativo de amostra, cada tarefa / encadeamento assíncrono em execução em cada serviço de enfileiramento de mensagens criará e manterá uma conexão separada para o RabbitMQ.

 using SeuNameSpace.Shared.Common.Interfaces;
 using SeuNameSpace.Shared.Common.Models;
 using RabbitMQ.Client;
 using o sistema;
 using System.Collections.Generic;
 using System.Text;

 namespace SeuNameSpace.MessageQueueing
 {
     classe pública MessageQueueConnection: IMessageQueueConnection
     {
    
         private ConnectionFactory _connectionFactory;
         private MessageQueueAppConfig _messageQueueAppConfig;
         IConnection privada _connection;

         public MessageQueueConnection (MessageQueueAppConfig messageQueueAppConfig)
         {
             _messageQueueAppConfig = messageQueueAppConfig;
         }

         /// < summary > 
  /// Criar conexão RabbitMQ 
  /// < / summary > 
  public void CreateConnection ()
         {
             _connectionFactory = novo ConnectionFactory ();

             _connectionFactory.HostName = _messageQueueAppConfig.MessageQueueHostName;
             _connectionFactory.UserName = _messageQueueAppConfig.MessageQueueUserName;
             _connectionFactory.Password = _messageQueueAppConfig.MessageQueuePassword;

             _connection = _connectionFactory.CreateConnection ();

         }

         IConnection public GetConnection ()
         {
             return _connection;
         }

     }
 } 


Declarando, Criando e Configurando Trocas e Filas RabbitMQ
Existem algumas maneiras pelas quais você pode configurar e criar trocas e filas do RabbitMQ. Você pode executar essas ações usando o console do RabbitMQ Web UI Management ou através das ferramentas de linha de comandos de gerenciamento do RabbitMQ. Outra opção é configurar trocas e filas programaticamente, o que eu escolhi fazer.

Depois de estabelecer uma conexão com o RabbitMQ, você pode começar a criar e configurar as trocas e filas do RabbitMQ programaticamente. Para o aplicativo de amostra, todas as trocas serão configuradas como trocas de fanout . Na classe MessageQueueConfiguration abaixo, o seguinte está sendo executado:

Cria um canal RabbitMQ a partir de uma conexão RabbitMQ estabelecida
Cria um objeto IBasicProperties para configurar a troca para ser persistente
Declara a troca com o nome da troca, o tipo de troca " fanout " e define a troca para ser durável sem exclusão automática.
Declara uma coleção de filas configurando cada fila para ser durável e sem exclusão automática.
Liga cada fila à troca para enviar mensagens para essas filas quando uma mensagem é recebida na troca.
Ao declarar trocas e filas de maneira programática, se a troca ou fila não tiver sido criada no servidor RabbitMQ, será neste ponto que elas serão criadas dinamicamente. As filas podem ser vinculadas a mais de uma troca.

Há muitas definições de configuração para escolher ao declarar trocas e filas. As principais configurações que você provavelmente desejará entender são:

Mensagens Persistentes - As mensagens persistentes serão gravadas no disco assim que chegarem à fila, enquanto as mensagens temporárias serão gravadas no disco apenas para que possam ser removidas da memória quando a memória ficar baixa. Mensagens persistentes também são mantidas na memória quando possível e somente removidas da memória quando a memória fica baixa.
Filas duráveis ​​e não duráveis - As filas duráveis ​​são mantidas em disco e, assim, sobrevivem às reinicializações do agente. Filas que não são duráveis ​​são chamadas de transitórias. Nem todos os cenários e casos de uso obrigam as filas a serem duráveis. A durabilidade de uma fila não torna as mensagens encaminhadas para essa fila duráveis. Se o intermediário for retirado e depois retomado, uma fila durável será declarada novamente durante a inicialização do intermediário, no entanto, somente as mensagens persistentes serão recuperadas.
Auto-Delete -Se uma fila estiver configurada para exclusão automática, a fila será excluída quando o último consumidor cancelar a assinatura.

Enviando uma mensagem para um RabbitMQ Exchange

Quando o Serviço de Enfileiramento de Mensagens do Gerenciamento de Inventário selecionava as transações de negócios pendentes da tabela TransactionQueueOutbound no banco de dados Gerenciamento de Inventário, extraía informações de carga para cada transação e transmitia a carga para o método SendMessage que publica a mensagem para a troca InventoryShipped RabbitMQ.

O RabbitMQ suporta o padrão de enfileiramento de mensagens de publicação / assinatura . O padrão de mensagens Publicar / Assinar é o local onde os remetentes de mensagens (editores ou produtores) publicam mensagens sem o conhecimento de quais assinantes, se houver, podem existir. Da mesma forma, assinantes ou consumidores, recebem apenas mensagens que exigem, sem o conhecimento de quais editores, se houver, existem.

Para publicar uma mensagem com o RabbitMQ, primeiro crie uma instância PublicationAddress e defina o nome da troca e as propriedades do tipo de troca. Para realmente enviar uma mensagem para a troca, o método BasicPublish é executado a partir de um canal RabbitMQ com o endereço de publicação, as propriedades básicas e a carga útil da mensagem sendo passada para o método. Ao enviar uma mensagem, a carga útil é enviada como uma matriz de bytes UTF8.

No método SendMessage abaixo, um bloco try / catch envolve o código que está enviando a mensagem para o RabbitMQ e, se ocorrer um erro ao tentar enviar a mensagem, o erro retornará ao Serviço de Enfileiramento de Gerenciamento de Inventário, onde ele deixará a transação comercial. como pendente na tabela TransactionQueueOutbound . Se ocorrer um erro ao enviar uma mensagem para o RabbitMQ, isso basicamente significa que o servidor RabbitMQ está inativo.

A implementação de tabelas intermediárias TransactionQueueInbound e TransactionQueueOutbound no SQL-Server torna todo o processo de enfileiramento de mensagens mais tolerante a falhas e mais fácil de monitorar e facilita a recuperação e a funcionalidade de repetição. A implementação de enfileiramento de mensagens sem tabelas de fila de mensagens intermediárias que participam de uma transação de confirmação / reversão do SQL Server torna a recuperação e a repetição da funcionalidade de erro muito mais difícil de implementar.


  /// < summary > 
  /// Enviar mensagem 
  /// < / summary > 
  /// < param    name = "entity" > < / param > 
  public ResponseModel <MessageQueue> SendMessage (MessageQueue entity)
 {
     ResponseModel <MessageQueue> response = new ResponseModel <MessageQueue> ();
     response.Entity = new MessageQueue ();

     try
     {
         string output = JsonConvert.SerializeObject (entidade);

         byte [] payload = Codificação.UTF8.GetBytes (saída);

         Cadeia de caracteres exchangeName = _exchangeName + " _" + _messageQueueAppConfig.MessageQueueEnvironment;

         PublicationAddress address = new PublicationAddress (ExchangeType.Fanout, 
 exchangeName,
 _messageQueueAppConfig.RoutingKey);

         _channel.BasicPublish (endereço, _basicProperties, payload);

         response.Entity.Payload = output;

         response.ReturnStatus = true ;
     }
     catch (exceção ex)
     {
         response.ReturnStatus = false ;
         response.ReturnMessage.Add (ex.Message);
     }

     resposta de retorno ;

 } 

Criando e configurando uma assinatura RabbitMQ
A maneira recomendada e mais conveniente de receber mensagens é configurar uma assinatura. No RabbitMQ, existem algumas opções de configuração diferentes para configurar uma assinatura. Para o aplicativo de amostra, as assinaturas são criadas usando o objeto Assinatura RabbitMQ . Uma vez criada, a assinatura consome de uma fila. As entregas recebidas podem ser recuperadas chamando Next () ou usando o objeto Subscription como um IEnumerator em um loop foreach.

No método InitializeRabbitMQSubscription , um objeto Subscription é criado e configurado declarando primeiro uma fila da mesma maneira ao declarar filas a serem ligadas a uma troca. Depois que a fila é declarada, ela é atribuída à assinatura e o objeto Subscription é atribuído a um canal RabbitMQ.

Code :)

 using SeuNameSpace.Shared.Common.Interfaces;
 usando SeuNameSpace.Shared.Common.Models;
 usando Newtonsoft.Json;
 usando RabbitMQ.Client;
 using System.Collections.Generic;
 using System.Text;
 usando RabbitMQ.Client.Events;
 usando RabbitMQ.Client.MessagePatterns;

 namespace SeuNameSpace.MessageQueueing
 {
     public class MessageQueueConfiguration: IMessageQueueConfiguration
     {
        
         private string _exchangeName;
         Lista particular <string> _boundedQueues;
         private MessageQueueAppConfig _messageQueueAppConfig;
         private readonly IMessageQueueConnection _messageQueueConnection;
         assinatura privada _ subscrição;
         private IBasicProperties _basicProperties;
         private _channel IModel;
         private string _originatingQueueName;

         /// < summary > 
  /// Construtor 
  /// < / summary > 
  /// < param    name = "exchangeName" > < / param > 
  /// < param    name = "messageQueueAppConfig" > < / param > 
  /// < param    name = "messageQueueConnection" > < / param > 
  public MessageQueueConfiguration ( string nome da troca, 
 MessageQueueAppConfig messageQueueAppConfig, 
 IMessageQueueConnection messageQueueConnection)
         {
             TransactionCode = nome da troca;

             _messageQueueAppConfig = messageQueueAppConfig;
             _messageQueueConnection = messageQueueConnection;
         }

  /// < summary > 
  /// Inicializa a Assinatura do RabbitMQ 
  /// < / summary > 
  /// < param    name = "queueName" > < / param > 
  public void InitializeRabbitMQSubscription ( string nome da fila)
         {
             _channel = _messageQueueConnection.GetConnection (). CreateModel ();

             string queue = queueName + " _" + _messageQueueAppConfig.MessageQueueEnvironment;

  _channel.QueueDeclare (fila: fila, 
 durável: verdadeiro
 exclusivo: falso
 autoDelete: false , 
 argumentos: null ); 

             _subscription = new Subscription (_channel, fila, false );

         }
       
     }

 } 


Consumindo e recebendo mensagens de uma fila RabbitMQ
Para o aplicativo de amostra, foi criada uma classe ReceiveMessages genérica que todos os serviços de enfileiramento de mensagens usarão para consumir mensagens de uma fila. A classe ReceiveMessages é criada como um serviço hospedado e é executada como uma tarefa assíncrona separada em cada serviço de enfileiramento de mensagens para cada microsserviço,

Como o Serviço de Enfileiramento de Mensagens do Gerenciamento de Inventário envia mensagens de remessa de estoque para a transferência de Remessa de Estoque , o Serviço de Enfileiramento do Gerenciamento de Pedidos de Vendas está simultaneamente assinando e escutando a fila de pedidos de vendas vinculada à troca de Remessa de Inventário . O Serviço de Enfileiramento de Mensagens do Gerenciamento de Pedidos de Vendas implementa a classe ReceiveMessages para receber mensagens.

No método GetMessagesInQueue , uma referência ao objeto Subscription é adquirida depois de ter sido criada anteriormente durante o processo de inicialização de conexão e assinatura.

No Serviço de Enfileiramento de Mensagens do Gerenciamento de Pedidos de Vendas, a Assinatura consome da fila de pedidos de vendas. As entregas recebidas são recuperadas usando a Assinatura como um IEnumerator em um loop foreach. Com cada iteração, um objeto BasicDeliverEventArg é retornado da assinatura. O BasicDeliverEventArg contém todas as informações sobre uma mensagem entregue de um intermediário AMQP.

O loop foreach irá iterar continuamente. Quando não houver mais mensagens na fila para processar, o loop permanecerá ocioso. O loop foreach começará automaticamente a iterar novamente quando mais mensagens entrarem na fila.

A classe ReceiveMessages faz referência a um componente do processador de mensagens customizado que contém métodos para processar entrada de transações de saída e atualizar tabelas de banco de dados. 

O Serviço de Enfileiramento de Mensagens do Gerenciamento de Pedidos de Vendas pegará a mensagem RabbitMQ de entrada e a desserializará em um objeto MessageQueue e passará o objeto desserializado para o método CommitInBoundMessage do processador de mensagens e o método confirmará a mensagem na tabela TransactionQueueInbound no banco de dados Sales Order Management .

Uma vez confirmada para a tabela TransactionQueueInbound , uma mensagem de confirmação é enviada ao servidor RabbitMQ, informando ao servidor que a mensagem pode ser removida da fila de mensagens de pedidos de vendas. Finalmente, o processador de mensagens é executado novamente para processar a mensagem confirmada na tabela TransactionQueueInbound para atualizar a quantidade enviada no pedido de vendas.

Bora codarr: 

 using System;
 using System.Collections.Generic;
 using System.Text;
 using System.Reactive.Subjects;
 using System.Threading;
 using System.Threading.Tasks;
 using Microsoft.Extensions.Hosting;
 using Microsoft.Extensions.Logging;
 using Microsoft.Extensions.Options;
 using SeuNameSpace.Shared.Common.Models;
 using SeuNameSpace.Shared.Common.Interfaces;
 using SeuNameSpace.Shared.Common.Models.MessageQueuePayloads;
 using Newtonsoft.Json;
 using RabbitMQ.Client;
 using RabbitMQ.Client.Events;
 using RabbitMQ.Client.MessagePatterns;

 namespace SeuNameSpace.MessageQueueing
 {

     classe pública ReceiveMessages: IHostedService, IDisposable
     {

         lista de somente leitura privada <IMessageQueueConfiguration> _messageQueueConfigurations;
         private readonly IMessageQueueConnection _messageQueueConnection;
         private readonly IMessageQueueProcessing _messageProcessor;
         private readonly MessageQueueAppConfig _appConfig;
         private readonly ConnectionStrings _connectionStrings;

         temporizador privado _timer;
         private booleano _running = false ;

         public ReceiveMessages (IMessageQueueConnection messageQueueConnection, 
 IMessageQueueProcessing messageProcessor, 
 MessageQueueAppConfig appConfig, ConnectionStrings connectionStrings, 
 Listar <IMessageQueueConfiguration> messageQueueConfigurations)
         {
             _messageQueueConnection = messageQueueConnection;
             _messageQueueConfigurations = messageQueueConfigurations;
             _connectionStrings = connectionStrings;
             _messageProcessor = messageProcessor;
             _appConfig = appConfig;
         }

  /// < summary > 
  /// Start (iniciar) 
  /// < / summary > 
  /// < param    name = "cancellationToken" > < / param > 
  /// < retorna > < / retorna > 
  public Task StartAsync (CancellationToken cancellationToken)
         {
             Console.WriteLine ( " Iniciando Recebendo Mensagens" );

             _timer = new Timer (GetMessagesInQueue, null , TimeSpan.Zero, 
 TimeSpan.FromSeconds (_appConfig.ReceivingIntervalSeconds));

             return Task.CompletedTask;
         }

  /// < summary > 
  /// Obter mensagens na fila 
  /// < / summary > 
  /// < param    name = "state" > < / param > 
  async privado void GetMessagesInQueue (estado do objeto )
         {
    
             if (_running == true )
             {
                 retorno ;
             }

             _running = true ;

             Console.WriteLine ( " Recebendo Mensagens em" + DateTime.Now);

             Assinatura de assinatura = _messageQueueConfigurations [ 0 ] .GetSubscription ();

             foreach (BasicDeliverEventArgs e na assinatura)
             {
                 string message = Encoding.UTF8.GetString (e.Body);

                 MessageQueue messageQueue = JsonConvert.DeserializeObject <MessageQueue> (message);

                 ResponseModel <MessageQueue> responseMessage = 
 await _messageProcessor.CommitInboundMessage (messageQueue, 
 _connectionStrings);

                 if (responseMessage.ReturnStatus == true )
                 {
                   
                     Console.WriteLine ($ " Message Committed: {messageQueue.TransactionQueueId}" );

                     subscription.Ack (e);
                    
                     await _messageProcessor.ProcessMessages (_appConfig.InboundSemaphoreKey, 
 _connectionStrings);

                 }

             }

         }
        

  public Task StopAsync (CancellationToken cancelamentToken)
         {
             Console.WriteLine ( " Parando" ).

             return Task.CompletedTask;
         }

         public void Dispose ()
         {

         }
     }
 } 


Melhores Práticas de Criação de Log de Microservices
A arquitetura de microsserviço oferece muitos benefícios, como a capacidade de usar diferentes pilhas de tecnologia, implantar aplicativos de forma independente, resolver pequenos problemas um por vez e muito mais. Mas o uso de microservices vem com um alto custo, pois eles são complexos. Não apenas em como eles se comunicam, mas também em como gerenciá-los. E eles ficam ainda mais complicados quando um ou mais serviços falham. Solução de problemas de microsserviços é difícil sem um mecanismo de log significativo.

Para o aplicativo de amostra, um banco de dados de log separado foi criado. Todas as mensagens da fila de mensagens que são enviadas e recebidas por meio do RabbitMQ também são roteadas para uma fila de mensagens de log. Um serviço Logging Queue Message Queue foi criado para registrar as mensagens em uma tabela MessagesSent ou uma tabela MessagesReceived no banco de dados de log centralizado.

Tomemos por exemplo a criação de um produto no microsserviço Gerenciamento de Estoque. Quando essa transação comercial ocorre, uma mensagem é enviada para a troca ProductUpdate e a mensagem é roteada para a fila de pedidos de vendas e a fila de pedidos de compra. Quando processados ​​com êxito por todos os serviços da fila de mensagens, três linhas serão adicionadas ao banco de dados de log. Um para a mensagem original enviada que foi inserida na tabela MessagesSent e duas linhas inseridas na tabela MessagesReceived ; cada um para mensagens recebidas pela fila de pedidos de vendas e pela fila de pedidos de compras.

O Serviço de Fila de Mensagens de Log mantém uma contagem de filas vinculadas a cada troca de RabbitMQ. Essa contagem é usada para reconciliar mensagens. Quando as mensagens tiverem sido reconciliadas, o serviço de enfileiramento de mensagens de registro enviará as mensagens de confirmação de volta através do RabbitMQ. No caso do exemplo de criação de produto, a fila de inventário receberá uma mensagem de confirmação e o Serviço de Enfileiramento de Mensagens do Gerenciamento de Inventário processará a mensagem e arquivará as linhas TransactionQueueOutbound em uma tabela TransactionQueueOutboundHistory .

Além disso, todas as exceções de erro do aplicativo também devem ser registradas em um banco de dados de log centralizado. As mensagens de erro de centralização podem ser feitas da mesma forma que qualquer outro tipo de mensagem via enfileiramento de mensagens do RabbitMQ.

Algumas boas informações para erros de registro incluem:

Data e hora - É recomendável usar a data e a hora do UTC, especialmente se os servidores estiverem sendo executados em diferentes fusos horários em um cenário de nuvem.
Empilhar erros Você poderia passar o objeto de exceção como um parâmetro para uma biblioteca de log.
Nome do Microservice - Isso ajudará você a diferenciar quais logs são de qual microsserviço.
Funções, classe e nomes de métodos - A função, classe ou nome do método em que ocorreu o erro, para que você não precise adivinhar onde está o problema.
Endereço IP - O endereço IP do servidor e o pedido do cliente. Essas informações facilitarão a identificação de um servidor não íntegro.
User-agent - O User-agent do aplicativo para saber quais navegadores ou usuários estão tendo problemas.
A contextualização do registro centralizado economizará tempo quando você precisar solucionar problemas no sistema.

Microservices e Bibliotecas Compartilhadas
No aplicativo de amostra, foi criada uma biblioteca compartilhada comum à qual todos os microservices fazem referência. A biblioteca compartilhada no aplicativo de amostra contém todos os modelos e interfaces para processamento de mensagens. A biblioteca compartilhada também contém funções e métodos de utilitário para serialização, gerenciamento de token, hashing e outras funcionalidades gerais de infraestrutura. A biblioteca compartilhada comum não contém lógica de negócios. 

À medida que fizemos a progressão de um monolito para uma arquitetura baseada em microsserviços, o tópico de bibliotecas compartilhadas em microsserviços continuou a ser um ponto de discórdia. Um dos principais objetivos dos microsserviços é criar serviços fracamente acoplados que possam ser alterados independentemente de outros microsserviços. A criação de nossas próprias bibliotecas “comuns” cria um acoplamento entre os projetos que dependem delas.

Como regra geral, não deve haver necessidade de colocar a lógica de negócios em uma biblioteca comum. Se você estiver fazendo isso, o contexto limitado de seus domínios de microsserviços estará provavelmente incorreto e / ou você não terá um microsserviço. Desenvolvedores de microsserviços precisam abraçar a realidade de que a duplicação de código entre microsserviços é realmente aceitável; até certo ponto. Duplicação de código dentro de um microsserviço específico não está bem.

É claro que a realidade é que haverá alguma necessidade de uma biblioteca compartilhada em uma arquitetura de microsserviço. Assim como a biblioteca compartilhada no aplicativo de amostra, o código em bibliotecas compartilhadas em uma arquitetura de microsserviço deve incluir apenas funções e classes que suportam a funcionalidade de infraestrutura comum em microsserviços.

Existem várias técnicas para gerenciar bibliotecas compartilhadas em uma arquitetura de microsserviço. Em um mundo Microsoft, as bibliotecas compartilhadas podem ser implantadas como pacotes Nuget versionados em microsserviços, permitindo que os vários microsserviços implementem a versão mais recente de uma biblioteca compartilhada quando desejado. Tomar cuidado para evitar fazer alterações importantes em uma biblioteca compartilhada é outra opção. O uso de funções sobrecarregadas pode ajudar a evitar a criação de uma quebra de mudança em uma biblioteca compartilhada.

Seguir os Princípios de Projeto do SOLID também pode ajudar . O SOLID é um dos conjuntos mais populares de princípios de design no desenvolvimento de software orientado a objetos. É um acrônimo mnemônico para os cinco princípios de design a seguir:

- Princípio da Responsabilidade Única
- Princípio Aberto / Fechado
- Princípio da Substituição de Liskov
- Princípio de Segregação de Interface
- Inversão de Dependência
=> O argumento para o Princípio da Responsabilidade Única e o Princípio Aberto / Fechado é relativamente simples: facilita a implementação do seu software e previne efeitos colaterais inesperados de mudanças futuras.

Instalando o aplicativo de amostra :)

Entre o Angular 6, o .NET Core 2.1 e o RabbitMQ, há muitas partes móveis a serem instaladas e configuradas para colocar o aplicativo de amostra em funcionamento. O aplicativo de exemplo também consiste em nove projetos do Visual Studio 2017.

Por mais empolgantes que sejam essas novas tecnologias, pode ser um Nightmare on Elm Street (huahua) tentando atualizar para a versão mais recente dessas tecnologias e lidar com todas as dependências que envolvem essas tecnologias, inclusive lidar com incompatibilidades de versões. E se você já atualizou para a versão mais recente de qualquer edição do Visual Studio, provavelmente sabe como a atualização dolorosa pode ser; ao ponto de que você frequentemente se arrepende da atualização. A natureza às vezes frágil dos upgrades do Visual Studio é quase sempre dois passos à frente, um passo para trás.

Na tentativa de tornar o aplicativo de amostra instalado e em execução em seu ambiente de desenvolvimento local o mais simples possível, descrevi abaixo os pré-requisitos e instale as etapas necessárias para começar a usar e executar.

Pré-requisitos de instalação de software:

- SQL Server Management Studio e SQL Server Express 2014 ou superior
- Visual Studio 2017 Professional ou Community Edition
- .NET Core 2.1
- RabbitMQ 3.7.9
- NodeJS 10.13.0 ou superior
- CLI Angular 6

Instalando o RabbitMQ Server - O RabbitMQ requer uma versão suportada de 64 bits do Erlang for Windows para ser instalada. Há um instalador do Windows para Erlang em http://www.erlang.org/downloads . Nota importante: o instalador Erlang deve ser executado usando uma conta administrativa, caso contrário, uma chave de registro esperada pelo instalador do RabbitMQ não estará presente. Uma vez que o Erlang tenha sido instalado, execute o instalador do RabbitMQ rabbitmq-server-3.7.9.exe, que pode ser baixado em https://www.rabbitmq.com/install-windows.html . Ele instala o RabbitMQ como um serviço do Windows e o inicia usando a configuração padrão.

Instalando a Ferramenta RabbitMQ Web UI Management - Para instalar a ferramenta RabbitMQ Web UI Management, um plug-in de gerenciamento precisa ser instalado da seguinte forma:

Abra uma janela de comando do Windows no modo de administrador
Altere o diretório para C:\Arquivos de Programas\RabbitMQ Server \ rabbitmq_server-3.7.9 \ sbin
A partir da linha de comando, execute: rabbitmq-plugins enable rabbitmq_management
Vá para o Windows Services e reinicie o serviço RabbitMQ. 
Vá para o navegador e digite o URL: http://localhost:15672 e o login padrão será o nome do usuário: guest, password: guest

Ou poderá usar uma imagem do Docker para RabbitMQ: https://docs.docker.com/samples/library/rabbitmq/

Faça o download do código fonte do aplicativo de amostra 

- O código-fonte do aplicativo de amostra pode ser baixado aqui no git. :)

Bancos de dados de aplicativos de exemplo - Depois de fazer o download do código-fonte, execute o SQL Server Management Studio como administrador e anexe os seguintes bancos de dados que residem na pasta de bancos de dados baixados:

- MS_AccountManagement_DEV
- MS_InventoryManagement_DEV
- MS_LoggingManagement_DEV
- MS_PurchaseOrderManagement_DEV
- MS_SalesOrderManagement_DEV

.NET Core 2.1 - Ao baixar e instalar o Visual Studio 2017 Professional ou o Community Edition, o .NET Core 2.1 deve ser instalado automaticamente com o Visual Studio. Se você já tiver o Visual Studio 2017, poderá verificar sua instalação acessando o menu Ferramentas e selecionando Obter ferramentas e recursos e isso iniciará o instalador do Visual Studio. A partir das opções do instalador, você pode verificar se o .NET Core 2.1 foi instalado.

Criar e executar os projetos de API da Web do aplicativo de amostra - Para verificar se tudo foi instalado corretamente, compile os quatro projetos de API da Web a seguir para o aplicativo de exemplo. Certifique-se de esperar um minuto ou dois ao abrir e construir esses projetos com o Visual Studio 2017, pois o Visual Studio precisará restaurar os pacotes necessários para compilar esses projetos quando o projeto for aberto.

- InventoryManagement -> CodeProject.InventoryManagement.WebApi.sln
- SalesOrderManagement -> CodeProject.SalesOrderManagement.WebApi.sln
- OrderManagement -> CodeProject.PurchaseOrderManagement.WebApi.sln
- AccountManagement -> CodeProject.AccountManagement.WebApi.sln

Esses projetos da API da Web foram configurados para usar SSL. Para evitar problemas de SSL, você precisará executar o projeto selecionando o perfil do IISExpress e selecionando o botão de execução, e o ASP.NET Core criará um certificado SSL. O Visual Studio perguntará se você deseja confiar no certificado auto-assinado que o ASP.NET Core gerou. Escolha sim para confiar no certificado. Como o Visual Studio é o Visual Studio, talvez seja necessário executar o projeto uma segunda ou terceira vez ou sair e recarregar o Visual Studio para confirmar que tudo está funcionando no projeto. Ao executar o projeto no Visual Studio, o navegador deve iniciar e exibir uma cadeia de conexão do banco de dados no navegador a partir do controlador Values.

Crie todos os projetos usando o .NET Core CLI - A interface de linha de comando (CLI) do .NET Core é uma nova cadeia de ferramentas de plataforma cruzada para o desenvolvimento de aplicativos .NET. O CLI é uma base sobre a qual ferramentas de nível superior, como IDEs (Integrated Development Environments), editores e orquestradores de compilação, podem ser usadas.

Existem nove projetos .NET Core no aplicativo de exemplo que precisam ser criados. Depois de construir manualmente os projetos da API da Web, o restante dos projetos pode ser criado usando um arquivo em lotes do DOS chamado _BuildAllProjects.bat que você pode encontrar na pasta Support. Este arquivo de lote do DOS executa o comando de compilação .NET Core CLI para cada projeto:

Let's Code in Console :)

 DotNet build SpawnProcesses \ SpawnProcesses
 dotnet build .. \ AccountManagement \ CodeProject.AccountManagement.WebApi
 dotnet build .. \ InventoryManagement \ CodeProject.InventoryManagement.MessageQueueing
 dotnet build .. \ InventoryManagement \ CodeProject.InventoryManagement.WebApi
 dotnet build .. \ LoggingManagement \ CodeProject.LoggingManagement.MessageQueueing
 dotnet build .. \ PurchaseOrderManagement \ CodeProject.PurchaseOrderManagement.MessageQueueing
 dotnet build .. \ PurchaseOrderManagement \ CodeProject.PurchaseOrderManagement.WebApi
 dotnet build .. \ SalesOrderManagement \ CodeProject.SalesOrderManagement.MessageQueueing
 dotnet build .. \ SalesOrderManagement \ CodeProject.SalesOrderManagement.WebApi 


Angular CLI 6.0.8 - O aplicativo front-end Angular 6 é construído e servido através do CLI Angular. Você pode verificar sua instalação da CLI Angular executando o comando da CLI Angular: ng version. Se o Angular CLI não estiver instalado, você pode instalá-lo a partir da janela de comando digitando npm install -g @ angular / cli @ 6.0.8 .

Crie o aplicativo front-end do Angular 6 - O aplicativo front-end do Angular 6 depende dos módulos do nó a serem instalados na pasta node_modules do projeto. A criação de todos os módulos do nó pode ser feita indo para a pasta Portal e abrindo o arquivo de solução do projeto do Visual Studio 2017 CodeProject.Portal.sln. Depois de abrir o projeto, Clique com o botão direito no arquivo packages.json e selecione Restore Packages . Se houver um arquivo packages-lock.json, exclua-o, caso contrário, os pacotes não serão restaurados. Uma vez que os pacotes foram instalados, você pode construir o projeto Angular 6 usando o Angular 6 CLI em uma janela de comando do DOS e navegar até a pasta Portal -> CodeProject.Portal e executar: ng build.

Executando os serviços de back-end do aplicativo de exemplo e o portal front-end.

Depois de ter tudo construído, você pode começar a executar o aplicativo de amostra. Primeiro, inicie todos os aplicativos de API da Web de backend e serviços de enfileiramento de mensagens executando o arquivo em lote do DOS _StartAllDevelopmentWebServersAndQueues.bat na pasta Support. Esse arquivo executa um aplicativo .NET Core personalizado chamado SpawnProcesses, que inicializa todos os processos de back-end do aplicativo de amostra.

O aplicativo SpawnProcesses iniciará um novo processo para cada um dos oito aplicativos back-end. Ao definir a propriedade CreateNoWindow como false para cada processo, forçará cada processo a ser executado na mesma janela do DOS. Isso é bom porque não polui seu ambiente com oito janelas separadas sendo abertas.

Se você precisar executar e depurar um ou mais dos serviços de back-end do Visual Studio, poderá definir uma propriedade como true ou false no arquivo appsettings.development.json no projeto SpawnProcesses para informar ao aplicativo quais processos específicos devem ser começado. Se você alterar qualquer configuração, basta recriar o projeto SpawnProcesses para que as configurações sejam adicionadas à pasta bin.

Let's Code :)

  if (startUpProcesses.InventoryManagementWebApi == true )
 {
         Console.WriteLine ( " Iniciando Gerenciamento de Inventário Web Api" );

         Process process1 = new Process ();
         process1.StartInfo.CreateNoWindow = false ;
         process1.StartInfo.UseShellExecute = false ;
         process1.StartInfo.RedirectStandardOutput = false ;
         process1.StartInfo.FileName = runningPath + @ " Support \ StartInventoryManagementWebApi.bat" ;
         process1.StartInfo.Arguments = runningPath;
         process1.Start ();

 }

 if (startUpProcesses.SalesOrderManagementWebApi == true )
 {
 Console.WriteLine ( " Iniciando o Sales Order Management Web Api" );
 Process process2 = new Process ();
 process2.StartInfo.CreateNoWindow = false ;
 process2.StartInfo.UseShellExecute = false ;
 process2.StartInfo.RedirectStandardOutput = false ;
 process2.StartInfo.FileName = runningPath + @ " Support \ StartSalesOrderManagementWebApi.bat" ;
 process2.StartInfo.Arguments = runningPath;
 process2.Start ();

 } 


Cada processo chama um arquivo em lotes do DOS que executa o comando de execução do .NET Core CLI para iniciar cada aplicativo. O snippet de código abaixo inicia o aplicativo da API da Web Gerenciamento de Inventário.


  dotnet run --verbosity m - lançamento do perfil CodeProject.InventoryManagement.WebApi --no-build 
Agora, com todos os serviços de back-end em funcionamento, agora podemos fornecer o aplicativo Angular 6 de front-end da web do aplicativo de amostra. Na janela de comandos do DOS, navegue até a pasta Portal -> CodeProject.Portal e execute o comando da CLI Angular: ng serve. Isso iniciará um servidor da Web Node.js Express no host local: 4200. Para acessar o aplicativo Portal Microservices, navegue para http: // localhost: 4200 em seu navegador.

Angular 6 Web Application - Pontos de Interesse
Eu não entrei muito no código do TypeScript do Angular 6 para o exemplo, mas abaixo está uma breve lista de pontos de interesse que você pode querer explorar:

 - Os módulos Gerenciamento de Estoque, Gerenciamento de Pedidos de Vendas e Gerenciamento de Pedidos de Compras são carregados como módulos carregados separadamente.

 - O aplicativo Angular 6 implementa os componentes de design de material angular que apresentam uma aparência e estilo alternativos, em comparação com o layout e o formato de inicialização tradicionais.

 - Um módulo Angular chamado auth0 / angular-jwt foi implementado e usa o JWT Helper Service do módulo para extrair informações de reclamação do lado do cliente do token da Web JSON do usuário, incluindo a extração da data de expiração do token que é usada para desconectar o usuário automaticamente seu token expirou.

Para obter mais informações sobre o Angular 6 e o ​​.NET Core 2.1, consulte o site da microsoft: https://docs.microsoft.com/pt-br/dotnet/core/whats-new/dotnet-core-2-1 

Resumo
No filme de Kubrick 2001: Uma Odisséia no Espaço,   havia um personagem fictício chamado HAL 9000 . A HAL é inicialmente considerada um membro confiável da tripulação, mantendo as funções do navio e interagindo com seus tripulantes humanos em pé de igualdade. No filme, a inteligência artificial do HAL é mostrada para triunfar facilmente. No entanto, à medida que o tempo avança, o HAL começa a funcionar mal de maneiras sutis e, como resultado, a decisão é tomada para desligar o HAL, a fim de evitar falhas mais graves.

A arquitetura de microsserviço é empolgante e tem muitas vantagens e, como o tal,  é confiável e envolvente. Mas, por melhores que sejam os microsserviços no papel, eles não são isentos de desafios, o maior dos quais é a sua complexidade adicional. Os microsserviços devem ser bem planejados, desenvolvidos e gerenciados. Comunicações entre processos precisam ser facilitadas, os dados devem ser compartilhados e / ou duplicados e todas as partes de um ecossistema de microsserviços devem ser continuamente monitoradas para rastrear comportamentos anormais e possíveis falhas. Como profissional de tecnologia da informação, cito o HAL 9000 - “ Eu ainda tenho o maior entusiasmo e confiança na missão” . Estou animado e esperançoso de que o destino dos microservices será muito melhor do que o destino que se tornou do HAL 9000.


Licença de uso :)

Este artigo, juntamente com qualquer código-fonte e arquivos associados, está licenciado sob a Licença Aberta do Projeto de Código (CPOL).