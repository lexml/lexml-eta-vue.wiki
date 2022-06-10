# Passos para atualizar o componente lexml-eta utilizado dentro do projeto lexml-eta-vue

## No projeto Lexml-eta
1. Executar o comando npm run prepublish (na pasta raiz do projeto)
1. Copiar os arquivos index.min.js e index.min.js.map gerados na pasta dist

## No projeto Lexml-eta-vue
1. "Ativar" a branch main
1. Colar os arquivos copiados no passo 2 para a pasta src/assets/js/lexml-eta
1. Fazer commit e push
1. "Ativar" a branch develop
1. Fazer merge git merge main
1. Fazer push
