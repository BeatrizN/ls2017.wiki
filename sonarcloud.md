# Aula 13: 25/10/2017 

Dando continuidade ao plano da disciplina, a atividade do encontro de hoje visa “ler” softwares existentes e ambientar-se com a organização e qualidade deles. Essa leitura dar-se-á por meio da análise estática de código open source, em particular, de uma ferramenta para análise estática de código, o SonarJava, empregado pelo Sonarqube e que pode ser utilizado gratuitamente por produtos open source via https://sonarcloud.io. O resultado da análise estática feita por esta ferramenta sobre a própria encontra-se [aqui](https://next.sonarqube.com/sonarqube/component_measures?id=org.sonarsource.java%3Ajava&metric=ncloc).  
  
**Esse projeto cujo link foi fornecido possui quantas linhas de código?**  
65729 Linhas de código.  
  
**Quantos “bugs” conhecidos?**  
0  
  
**Há “code smells”?**  
Sim. Code Smells = 184  
  
**Quantos testes fazem parte do projeto?**  
Teste de unidade 2322  
  
**Há muito código duplicado?**  
Há 1433 linhas de código duplicado. É uma quantidade considerável, mas levando em consideração a quantidade total de linhas de código desse software a duplicidade está em apenas 2,18% do projeto.
  
**Localize alguma duplicidade e verifique o que poderia ser feito para eliminar essa duplicidade.**  
<pre>  
  private static boolean matches(String[] expectedLines, List<String> lines) {  
    boolean result;  
    if (expectedLines.length <= lines.size()) {  
      result = true;  
      Iterator<String> it = lines.iterator();  
      for (int i = 0; i < expectedLines.length; i++) {  
        String line = it.next();  
        if (!line.equals(expectedLines[i])) {  
          result = false;  
          break;  
        }  
      }  
    } else {  
      result = false;  
    }  
    return result;  
  }  
  
Para eliminar essa duplicidade, esse método poderia ter sido armazenado em uma
biblioteca em quando fosse necessário a utilização desse método bastaria 
invoca-lo, sem a necessidade de repetir código.  
</pre>
**Qual a classe testada que possui o maior percentual de cobertura mas que é menor que 100%?**  
É a classe BaseTreeVisitor.java com 99.5% de cobertura.