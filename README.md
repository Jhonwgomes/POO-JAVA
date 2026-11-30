# POO-JAVA
☕ Sr. Grão | Sistema de Gerenciamento de Produtos
   
Sobre o projeto
Sistema de gerenciamento de produtos desenvolvido em Java para a disciplina de Programação Orientada a Objetos do curso de Sistemas de Informação da Universidade Federal Fluminense (UFF).

O projeto foi inspirado na minha experiência profissional em uma cafeteria em Rio das Ostras (RJ), onde identifiquei dificuldades no controle de estoque, na obtenção de informações e na realização de operações simultâneas.

O objetivo é comparar o processamento sequencial e concorrente, avaliando desempenho, escalabilidade e consistência dos dados. Os registros e as regras comerciais são fictícios.
Tecnologias e conceitos
  Tecnologia          Aplicação
  Java                Desenvolvimento da aplicação
Eclipse IDE         Ambiente de desenvolvimento
ExecutorService     Gerenciamento de threads
synchronized        Sincronização de recursos compartilhados
SplittableRandom    Geração de registros fictícios
Java Collections    Manipulação de objetos e repositórios
Java I/O            Leitura e escrita de arquivos
System.nanoTime()   Medição de desempenho

O projeto aplica encapsulamento, herança, polimorfismo, classes abstratas, interfaces e sobrescrita de métodos, sem dependências externas.
Funcionalidades
1. Geração de dados
Geração sequencial e concorrente de arquivos CSV com diferentes volumes de registros:

  Arquivo     Registros
  Pequeno           500
Médio           5.000
Grande         50.000
Gigante       500.000
2. Leitura e instanciação
Leitura dos arquivos, conversão das linhas em objetos das subclasses de Produto e armazenamento em List<Produto>. A versão concorrente distribui o parsing em blocos entre as threads.
3. Gerenciamento de produtos
- Adição, remoção e busca por ID.
- Exportação de registros em CSV ou TXT.
- Simulação de 16.000 operações sobre uma cópia do repositório.
- Validação da quantidade final de produtos.
- Comparação entre repositórios sequencial e concorrente.
Arquitetura
```mermaid
classDiagram
    Produto <|-- Cafe
    Produto <|-- Bebida
    Produto <|-- Salgado
    Produto <|-- Doce
    Repositorio <|.. RepositorioSequencial
    Repositorio <|.. RepositorioConcorrente
    Formatador <|.. FormatadorCSV
    Formatador <|.. FormatadorTXT
    class Produto {
        <<abstract>>
    }
    class Repositorio {
        <<interface>>
    }
    class Formatador {
        <<interface>>
    }
```
O ExecutorService distribui tarefas entre threads. O repositório concorrente utiliza métodos synchronized para proteger o HashMap compartilhado. Os produtos são imutáveis e a exportação utiliza uma cópia dos dados para evitar manter o lock durante a escrita do arquivo.
Estrutura do projeto
Cafeteria/
├── src/
│   ├── Main.java
│   ├── Produto.java
│   ├── Cafe.java
│   ├── Bebida.java
│   ├── Salgado.java
│   ├── Doce.java
│   ├── Fabrica.java
│   ├── Gerador.java
│   ├── Leitor.java
│   ├── Repositorio.java
│   ├── RepositorioSequencial.java
│   ├── RepositorioConcorrente.java
│   ├── Formatador.java
│   ├── FormatadorCSV.java
│   ├── FormatadorTXT.java
│   ├── Simulador.java
│   └── Benchmark.java
├── dados/
│   ├── pequeno.csv
│   ├── medio.csv
│   ├── grande.csv
│   ├── gigante.csv
│   └── medicoes.csv
└── README.md
Como executar
É necessário ter o JDK 17 ou superior instalado. Os benchmarks de referência utilizaram OpenJDK 21.

Na pasta que contém src/, compile:
mkdir out
javac -encoding UTF-8 -d out src/*.java
Caso o curinga não funcione no Windows:
javac -encoding UTF-8 -d out -sourcepath src src/Main.java
Abra o menu interativo:
java -Xmx768m -cp out Main
Gere os quatro arquivos:
java -Xmx768m -cp out Main gerar
Execute o benchmark:
java -Xmx768m -cp out Main benchmark
O benchmark pode levar alguns minutos e sobrescreve os arquivos de entrada e dados/medicoes.csv.
Análise de desempenho
São avaliados 60 cenários: três etapas, quatro volumes de registros e cinco modos de execução (sequencial direto e ExecutorService com 1, 2, 4 ou 8 threads). Cada cenário prevê dois aquecimentos descartados e cinco medições válidas.

O speedup é calculado pela divisão do tempo médio sequencial pelo tempo médio da versão avaliada. Valores superiores a 1 indicam ganho de desempenho.
Resultados de referência --- 500.000 registros
  Etapa           Sequencial   Melhor versão com threads   Threads   Speedup
  Geração          439,01 ms                   171,27 ms         8     2,56×
Leitura          752,33 ms                   323,56 ms         4     2,33×
Repositório       42,71 ms                    44,95 ms         4     0,95×

Os valores são provenientes do CSV completo de referência, obtido em ambiente Linux com OpenJDK 21. O ZIP original contém um CSV parcial de uma execução anterior; o arquivo completo medicoes_cafeteria.csv deve ser publicado separadamente ou o benchmark deve ser executado novamente.

A geração e a leitura de grandes arquivos apresentaram ganhos com a concorrência. Já o repositório apresentou limitações de desempenho, possivelmente associadas à disputa pelos locks e ao custo de gerenciamento das threads.

As estimativas para o computador pessoal (Intel Core i5 de 10ª geração, 16 GB de RAM, SSD NVMe M.2 e Windows 11) não constituem medições experimentais.
Integridade dos dados
A simulação verifica a seguinte condição:
Quantidade final = Quantidade inicial + Adições bem-sucedidas - Remoções bem-sucedidas
A verificação de contagem é uma medida de consistência, não uma prova de ausência de todos os erros de concorrência.
Próximos passos
- [ ] Interface gráfica e integração com banco de dados.
- [ ] Controle de estoque e validade.
- [ ] Registro de vendas presenciais e delivery.
- [ ] Relatórios de vendas por período e horários de pico.
- [ ] Análise de sazonalidade para planejamento financeiro.
- [ ] Dashboard de indicadores e implantação em cloud.
Uso de inteligência artificial
O ChatGPT foi utilizado como apoio à estruturação, elaboração e revisão do código, compreensão de conceitos, análise de desempenho e documentação. As soluções propostas por IA devem ser revisadas e testadas.
Referências
- Oracle --- Java SE 21 API
- Amdahl, G. M. (1967) --- Validity of the single processor approach to achieving large scale computing capabilities
Autor
Jhon Wesllyn Gomes dos Santos

Estudante de Sistemas de Informação na UFF e estagiário de Infraestrutura em Cloud, com interesse em computação em nuvem, automação, FinOps e otimização de recursos computacionais.
Projeto acadêmico | Universidade Federal Fluminense | 2026
