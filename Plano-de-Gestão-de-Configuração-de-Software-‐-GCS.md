## Itens de Configuração (ICs)
<table>
  <tr>
    <th>Código Fonte</th>
    <th>codigo-fonte-backend-v1.0</th>
  </tr>
  <tr>
    <td>Autor</td>
    <td>Equipe de desenvolvedores</td>
  </tr>
  <tr>
    <td>Descrição</td>
    <td>Código utilizado para desenvolvimento do sistema</td>
  </tr>
  <tr>
    <td>Responsável</td>
    <td>Equipe Desenvolvedores</td>
  </tr>
<tr>
    <th>Servidor Web</th>
    <th>servidor-web-aws-v1.0</th>
  </tr>
  <tr>
    <td>Autor</td>
    <td>AWS</td>
  </tr>
  <tr>
    <td>Objetivo</td>
    <td>Guardar informações sobre os dados do sistema</td>
  </tr>
  <tr>
    <td>Responsável</td>
    <td>Equipe de desenvolvedores</td>
  </tr>

  <tr>
    <th>Hardware</th>
    <th>hardware-v1.0</th>
  </tr>
  <tr>
    <td>Autor</td>
    <td>Equipe de infraestrutura</td>
  </tr>
  <tr>
    <td>Objetivo</td>
    <td>Suportar o sistema operacional, os programas necessários e hostear o servidor web</td>
  </tr>
  <tr>
    <td>Responsável</td>
    <td>Equipe de infraestrutura</td>
  </tr>

  <tr>
    <th>Versão da linguagem de programação</th>
    <th>python-3.9.7</th>
  </tr>
  <tr>
    <td>Autor</td>
    <td>Python Versão 3.9.7</td>
  </tr>
  <tr>
    <td>Objetivo</td>
    <td>Manter a versão do código uniforme para todos os desenvolvedores</td>
  </tr>
  <tr>
    <td>Responsável</td>
    <td>Equipe de desenvolvedores</td>
  </tr>

  <tr>
    <th>Dependência de bibliotecas externas</th>
    <th>bibliotecas-externas-v1.0</th>
  </tr>
  <tr>
    <td>Autor</td>
    <td>Autores das bibliotecas</td>
  </tr>
  <tr>
    <td>Objetivo</td>
    <td>Manter as bibliotecas do código atualizadas para todos os desenvolvedores</td>
  </tr>
  <tr>
    <td>Responsável</td>
    <td>Equipe de desenvolvedores</td>
  </tr>

  <tr>
    <th>Sistema Operacional</th>
    <th>so-windows-11</th>
  </tr>
  <tr>
    <td>Autor</td>
    <td>Windows 11</td>
  </tr>
  <tr>
    <td>Objetivo</td>
    <td>Manter a mesma versão do sistema para todos os desenvolvedores</td>
  </tr>
  <tr>
    <td>Responsável</td>
    <td>Equipe de desenvolvedores</td>
  </tr>

  <tr>
    <th>Contrato com prefeitura</th>
    <th>contrato-prefeitura-v1.0</th>
  </tr>
  <tr>
    <td>Autor</td>
    <td>Prefeitura e Departamento jurídico</td>
  </tr>
  <tr>
    <td>Objetivo</td>
    <td>Atualização do contrato</td>
  </tr>
  <tr>
    <td>Responsável</td>
    <td>Departamento jurídico</td>
  </tr>

  <tr>
    <th>Acesso de APIs</th>
    <th>acesso-apis-v1.0</th>
  </tr>
  <tr>
    <td>Autor</td>
    <td>Autores das APIs</td>
  </tr>
  <tr>
    <td>Objetivo</td>
    <td>Garantir o acesso atualizado e sem erros das APIs</td>
  </tr>
  <tr>
    <td>Responsável</td>
    <td>Equipe de desenvolvedores</td>
  </tr>

  <tr>
    <th>Documentação de processos</th>
    <th>documentacao-processos-v1.0</th>
  </tr>
  <tr>
    <td>Autor</td>
    <td>Equipe de engenharia de software</td>
  </tr>
  <tr>
    <td>Objetivo</td>
    <td>Manter documentação atualizada de todos os processos do software</td>
  </tr>
  <tr>
    <td>Responsável</td>
    <td>Responsável: Equipe de engenharia de software</td>
  </tr>
 <tr>
    <th>Acesso ao banco de dados</th>
    <th>db-aws-v1.0</th>
  </tr>
  <tr>
    <td>Autor</td>
    <td>AWS</td>
  </tr>
  <tr>
    <td>Objetivo</td>
    <td>Garantir o acesso atualizado e sem erros dos bancos de dados</td>
  </tr>
  <tr>
    <td>Responsável</td>
    <td>Equipe de engenharia de software</td>
  </tr>
</table>

## Regras para Identificação dos ICs
- Nome único e claro: Utilize nomes claros e objetivos para cada IC. 

Exemplos:
`codigo-fonte-backend-v1.0`
`servidor-web-aws-v1.0`
`python-3.9.7`

- Versão: Indique a versão de cada IC no nome para acompanhar as mudanças.

Exemplos:
`python-3.9.7`
`db-aws-v1.0`

- Responsável: Definição clara de quem é o responsável por cada IC para facilitar a comunicação e manutenção.

## Regras para Organização no Repositório

### Organização
- Organização de ICs por categorias claras dentro do repositório.

Exemplo:
`codigo-fonte`
`infraestrutura`
`documentacao`
`contratos`

### Nomes e Versões
- Utilizar convenção para nomenclaturas padrão para identificar claramente ICs e suas versões.

Exemplo: 
`codigo-fonte-backend-v1.0`
`servidor-web-aws-v1.0`

### Backup e Recuperação: 
- Sempre faça backups regulares dos ICs críticos, como banco de dados e código fonte.

## Regras para Controle de Mudanças e Versionamento

### Controle de Versão
- Utilização do Git para controlar as versões dos ICs.

Exemplo:
`python-3.9.7 → python-3.9.8 (se houver atualização)`

### Commits e Pull Requests
- Cada alteração deve ser registrada com uma mensagem de commit clara e objetiva. 
- Todas as mudanças devem ser feitas via pull request e revisadas pela equipe.

### Testes e Validação
- Certifique-se de que todos os ICs críticos (como o código-fonte e o banco de dados) sejam testados automaticamente antes de serem integrados.


