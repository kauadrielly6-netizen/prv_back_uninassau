## Perguntas (Git e GitHub - básico)
1. Qual a diferença entre `git init` e `git clone`?
Git init cria um repositório do zero, já o git clone cria uma cópia de um repositório que já existe em outro lugar.

2. O que faz o comando `git status`?
 O git status serve basicamente pra agente saber o que esta acontecendo no repositório naquele momento.

3. Para que serve o `git add` antes do `git commit`?
 Se usar o git commit antes do git add ele não terá nada preparado no índice e não criará uma nova versão das minhas modificações.

4. Qual a diferença entre `git pull` e `git fetch`?
  O git pull baixa as informações e já aplica ao meu código, já git fetch só salva as informações do servidor sem alterar seus arquivos.
  
5. O que é um branch e por que ele é usado? 
 serve para isolar o desenvolvimento e evitar que o código principal quebre.

6. O que é um Pull Request no GitHub?
  ele é usado quando termina um trabalho em uma branch e quer enviar essas mudanças paraa branch principal do projeto.

7. Explique a diferença entre branch de origem e branch de destino em um PR.
  A branch original é aquela onde foram feitas as alterações e de onde o codigo está vindo, já a branch de destino é a que vai receber as mudanças ou seja pra onde ele vai ser enviado.

8. O que acontece se duas pessoas alterarem a mesma linha de um arquivo em branches diferentes?
 Ocorre um conflito de merge.

9. Para que serve o arquivo `.gitignore`?
  Serve para definir quais arquivos ou pastas o git deve ignorar.

10. Qual é a função do `README.md` em um projeto?
 É basicamente o arquivo onde eu explico sobre o meu projeto, tipo o que ele faz, como usar e como rodar.