# Comandos  
#### a. Exibir o conteúdo de um arquivo, via linha de comandos, com as linhas numeradas.
<pre>cat "nome do arquivo" -n</pre>
#### b. Apresentar os nomes dos arquivos com a extensão .java, contidos em determinado diretório, em ordem decrescente do número de linhas.
<pre>wc -l *java | sort -r -g</pre>
#### c. Assumindo que todos os arquivos de teste possuem o sufixo Test.java, contar quantos desses arquivos estão presentes em um dado diretório.
<pre>ls "nome do diretório" | grep "Test.java" | wc -l</pre>
#### d. Listar todos os arquivos com a extensão .java que possuem a sequência de caracteres main.
<pre>grep "main" *java</pre>  
## Atividade Supervisionada:
#### I. Qual a função do comando history; 

#### II. Qual o utilitário empregado para exibir a documentação de determinado comando? 

#### III. Qual a função do utilitário ou comando rsync? 

#### I qual o comando para acompanhar as mudanças em um arquivo de texto, por exemplo, um arquivo de log?