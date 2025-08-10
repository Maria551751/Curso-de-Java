# Entendendo a Configuração do Ambiente Java
Neste conteúdo você vai aprender:

# O que é o ambiente Java e por que configurá-lo corretamente
- Quais são as principais distribuições do JDK disponíveis
- Como instalar o JDK no seu sistema
- Como configurar a variável de ambiente PATH para usar os comandos Java
- Como verificar se a instalação foi realizada com sucesso
- Quais ferramentas facilitam a gestão e troca de versões do Java
- O que é o ambiente Java?
O ambiente Java é o conjunto de ferramentas e configurações necessárias para você escrever, compilar e executar programas Java no seu computador. Ele inclui o JDK (Java Development Kit) e a configuração correta do sistema para usar os comandos do Java.

# Por que configurar o ambiente Java?
Sem o JDK e o PATH configurados, seu computador não reconhecerá os comandos Java, impedindo que você compile e rode seus programas. Um ambiente configurado corretamente é a base para programar e desenvolver em Java com sucesso.

# Principais distribuições do JDK
- Oracle JDK
A versão oficial da Oracle, usada comercialmente, com suporte e atualizações. Recentemente, requer licença para uso empresarial em algumas versões.

- OpenJDK
Versão open source e gratuita do JDK, base para várias outras distribuições. Muito usada pela comunidade.

# Distribuições baseadas em OpenJDK
Existem várias opções feitas a partir do OpenJDK, como:

- Amazon Corretto (gratuita e com suporte da Amazon)

- Adoptium, Azul Zulu, BellSoft Liberica, entre outras.

Todas são compatíveis para desenvolver e executar programas Java.

# Passos básicos da configuração:
- Instalar o JDK
Escolha e baixe uma distribuição adequada para seu sistema (Oracle JDK ou alguma distribuição derivada do OpenJDK).

# Configurar a variável de ambiente PATH

- Permite usar os comandos java e javac no terminal de qualquer pasta.

- Fundamental para rodar, compilar e testar seus programas Java sem complicação.

# Verificar a instalação
Teste com os comandos no terminal:

java -version
javac -version

           Eles devem mostrar a versão correta do Java.

Ferramentas para facilitar a gestão do Java
SDKMAN! (Linux e macOS)
É uma ferramenta que ajuda a instalar, atualizar e trocar versões diferentes do Java (e outras SDKs) facilmente, sem precisar configurar tudo manualmente.

#####

javac = java compiler (aquele que vai transformar o codigo fonte em bytecode); 
JVM = maquina responsavel por fazer o codigo bytecode seja enviado para o computador;
bibliotecas = são APIs que vamos poder utilizar para tornar o codico mais atrativos e com mais funcionalidades;

# Quem quiser usar o java vai usar o JRE
JRE(Java Runtime Environment) = Ambiente de execução java 
Ele é composto por duas partes, a JVM(Maquina virtual java) e as bibliotecas
JVM = é como se fosse um computador virtual 

 # PARTES INTERNAS DA JVM 
  - Loader = (parte interna da JVM que vai carregar o bytecode na memoria da minha maquina virtual)/verificador = (vai verificar se esse codigo pode ser executado sem problema algum)

  - Interpretador = (ele vai pegar o codigo em bytecode e transformar diretamente pro codigo nativo da maquina) / Gerenciador de memoria = (vai tratar como que os codigos e as variaveis vão ser gerenciadas na memoria da JVM)

  - Compilador JIT(just in time) = serve para dar um ganho de performace muito grande 



  # PARTES INTERNAS DE JDK
  - o JDK  possui o JRE dentro dele 
  - além de possuir a linguagem JavaLang 
  - e um conjunto de ferramentas que chamamos de JavaTools(as ferramentas são Javac; Debugger(vai permitir que vc verifique se o programa está sendo executado em tempo real. verificando e testando conteudos de variaveis, ou acesso ao seu banco de dados))
  - vai ter varias APIs 
  - IDE


# Quem quer desenvolver para java vai usar o JDK
JDK(Java development kit)= kit de desenvolvimento java
