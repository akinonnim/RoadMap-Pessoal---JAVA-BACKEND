# RoadMap-Pessoal---JAVA-BACKEND

<sub>Repositório de documentação de estudos para criação de<br> uma biblioteca pessoal de conteúdo teórico e prático de consulta pública.</sub>

<img src="java-svgrepo-com.svg" align="right" width="350"> <br>
<br>

Ao longo do ano de 2025, terminei minha graduação em Tecnologia em Análise e Desenvolvimento de Sistemas. Ao final dessa
jornada me encontrei em uma incógnita: não possuo especialização técnica. O currículo de uma graduação tende a ser o mais
generalista possível, então torna-se comum que o aluno seja exposto a uma série de linguagens e tecnologias — por vezes
de forma superficial — e não tenha um foco definido, que muitas vezes é escolhido pela primeira experiência de estágio.

Eu já havia escolhido Java como "carro-chefe" de carreira; porém, por conta de dúvidas e — principalmente — da famosa
_síndrome do impostor_, acabei perdendo o foco, fora o fato de que tive meu primeiro emprego como desenvolvedor React.
Agora, formado e em busca de recolocação, Java volta ao meu caminho como opção sólida e com mercado relativamente
aquecido.
Este repositório tem como objetivo documentar meu desenvolvimento com a linguagem enquanto construo um portfólio de conhecimento.
<br>
<br>

```java
public class HelloWorld {

    public static void main(String[] args) {
        System.out.println("Olá, GitHub! Aqui começa minha jornada Java pessoal!");
    }
}
```

<br>

## Estrutura do Planejamento de Estudos

Não estipulei prazo, mas defini pequenos objetivos mediante uma análise de algumas vagas em sites conhecidos de busca de emprego.
Listei em um diagrama localmente e apresento abaixo a listagem de tópicos que apareceram com certa frequência nas buscas por vagas.

~~Não listei outras tecnologias como React, que têm sido um diferencial em algumas posições de pleno em diante; como meu objetivo é iniciar este repositório do zero, não faz sentido expandir muito para fora do ecossistema do Java.~~

A listagem é simples, organizada em tópico principal e subtópico. A ordem dos itens listados não necessariamente é a melhor para o aprendizado.

|                 **Tópico**                  |                                                          **Subtópico**                                                           |
| :-----------------------------------------: | :------------------------------------------------------------------------------------------------------------------------------: |
|                   Sintaxe                   |                                 Tipos primitivos de dados, declarações simples, saídas de texto                                  |
|              Classes e Objetos              |                     O que é e para que serve uma classe/objeto, atributos e manipulação simples de atributos                     |
|            Orientação a Objetos             |                                        Abstração, Herança, Polimorfismo e Encapsulamento                                         |
|                  Interface                  | Contratos de implementação, múltipla implementação, métodos e variáveis, palavras-chave e novidades das versões recentes do Java |
|       Interfaces e Classes Abstratas        |                            Definição de comportamentos, abstrações e outras questões dentro do código                            |
|             Estruturas de Dados             |                        Arrays, `ArrayList`, `HashMap`, `HashSet`, `Stack`, `Queue`, `TreeSet` e `TreeMap`                        |
| Estruturas de Controle, Decisão e Repetição |                        `if`, `else`, `switch`, operador ternário, `for`, `for-each`, `while` e `do-while`                        |
|              Saber quando usar              |                                                      `List`, `Set` e `Map`                                                       |
|               Diferença entre               |                                              `ArrayList`, `LinkedList` e `HashMap`                                               |
|            Manipulação Eficiente            |                                         Strings, Lambdas, Multithreading e Concorrência                                          |
|            Programação Funcional            |                                   Funções puras, imutabilidade, Lambdas, Interfaces Funcionais                                   |
|              Exceptions e JVM               |                  Hierarquia de Exceptions, `try-catch`, `try-with-resources`, JVM (Garbage Collector e memória)                  |
|                     JPA                     |                                                 ORM, Abstração, JPQL, Anotações                                                  |
|                    JUnit                    |                                                         Testes Unitários                                                         |
|                   Mockito                   |                                                        Simulações (Mocks)                                                        |

<br>

> Apesar de _JUnit_ e _Mockito_ serem frameworks — assim como o Spring Boot, pelo que pude pesquisar de forma superficial — vou considerá-los como parte integrante do ciclo de aprendizado Java por aparecerem como requisitos básicos da linguagem em algumas vagas, e não como frameworks "diferenciais".

<br>
<br>

## Framework

<img src="spring-boot-svgrepo-com.png" align="left" width="350"> <br>
<br>
<br>
<br>
O principal framework do Java na atualidade é, sem dúvida, o Spring — uma ferramenta baseada em Java e de código aberto que objetiva a implementação de aplicações Web e microsserviços versáteis e extremamente dinâmicos, sem complexidade desnecessária. Essa ferramenta se encaixa na proposta de estudo pois complementa uma série de habilidades relacionadas ao pensamento de um sistema completo, que se integre, por exemplo, a um banco de dados relacional — além do adicional de pôr os pés no domínio da arquitetura de software enquanto se estuda Spring.
<br>

|    **Tópico**    |                                              **Subtópico**                                              |
| :--------------: | :-----------------------------------------------------------------------------------------------------: |
|   Spring Core    |        IoC, DI, Beans, `@Component`, `@Service`, `@Repository`, `@Controller` e escopos de bean         |
|   Spring Boot    | Starters, Auto-configuração, Actuator, Embedded Server, CLI & Initializr, `application.properties`/YAML |
| Spring Web / MVC |                         REST, HTTP, Model-View-Controller, `DispatcherServlet`                          |
| Spring Data JPA  |  JPA (Jakarta Persistence), Hibernate, ORM, Entidades, Mapeamento, Repositórios, JPQL e Native Queries  |
| Spring Security  |                      Autenticação, Autorização, Filtros de Segurança, JWT e OAuth2                      |
| Bean Validation  |  Validação de dados, anotações (`@Valid`, `@NotNull`, `@NotBlank`) e tratamento de erros de validação   |

<br>
<br>
