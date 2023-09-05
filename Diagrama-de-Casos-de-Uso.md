# Diagrama

![image](https://github.com/LucBonnet/helps/assets/36719698/14063fbe-3a50-4d35-a106-44ad4afe3844)

# Especificação dos casos de uso:

## UC01 - Solicitar serviço
<table>
  <tr>
    <th align="left">Identificação</th>
    <td>UC01 - Solicitar serviço</td>
  </tr>
  <tr>
    <th align="left">Função</th>
    <td>Este caso de uso descreve as etapas necessárias para o cliente solicitar um serviço.</td>
  </tr>
  <tr>
    <th align="left">Atores</th>
    <td>Cliente, prestador.</td>
  </tr>
  <tr>
    <th align="left">Pré-condição</th>
    <td>O cliente deve estar autenticado como cliente e o prestador deve estar autenticado como prestador.</td>
  </tr>
  <tr>
    <th align="left">Pós-condição</th>
    <td>A lista de serviços será atualizada.</td>
  </tr>
  <tr>
    <th align="left">Fluxo principal</th>
    <td>
      1. O cliente seleciona a opção nova solicitação.<br/>
      2. O sistema exibe um formulário de solicitações em branco.<br/>
      3. O cliente preenche o formulário com as informações do serviço.<br/>
      4. O sistema registra a solicitação.<br/>
      5. O prestador seleciona a opção visualizar serviços.<br/>
      6. O sistema exibe as áreas de atuação do prestador.<br/>
      7. O prestador seleciona a área de atuação desejada.<br/>
      8. O sistema exibe as solicitações.<br/>
      9. O prestador aceita a solicitação.<br/>
      10. O sistema informa o cliente.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">Fluxo Alternativo: <br/>Solicitação recusada</th>
    <td>Após a etapa 8 do fluxo o principal:<br/>
      9. O prestador recusa a solicitação.
      </td>
  </tr>
</table>

<br/>

## UC02 – Detalhar o serviço
<table>
  <tr>
    <th align="left">Identificação</th>
    <td>UC02 – Detalhar o serviço</td>
  </tr>
  <tr>
    <th align="left">Função</th>
    <td>Este caso de uso descreve as etapas necessárias para o cliente detalhar um serviço.</td>
  </tr>
  <tr>
    <th align="left">Atores</th>
    <td>Cliente, prestador.</td>
  </tr>
  <tr>
    <th align="left">Pré-condição</th>
    <td>O cliente deve estar autenticado como cliente e o prestador deve estar autenticado como prestador.</td>
  </tr>
  <tr>
    <th align="left">Pós-condição</th>
    <td></td>
  </tr>
  <tr>
    <th align="left">Fluxo principal</th>
    <td>
      1. O cliente seleciona o serviço desejado.
      2. O sistema disponibiliza um chat entre cliente e prestador.<br/>
      3. O cliente detalha o serviço iniciando uma conversa.<br/>
      4. O sistema atualiza as informações do chat para o prestador.<br/>
      5. O prestador analisa as informações e conversa com o cliente.<br/>
    </td>
  </tr>
</table>

<br/>

## UC03 - Marcar visita
<table>
  <tr>
    <th align="left">Identificação</th>
    <td>UC03 - Marcar visita</td>
  </tr>
  <tr>
    <th align="left">Função</th>
    <td>Estabelecer uma comunicação entre Prestador e Cliente para definir a data da visita e marca-la</td>
  </tr>
  <tr>
    <th align="left">Atores</th>
    <td>Prestador e cliente</td>
  </tr>
  <tr>
    <th align="left">Pré-condição</th>
    <td>O Prestador e o Cliente terem aceitado o serviço</td>
  </tr>
  <tr>
    <th align="left">Pós-condição</th>
    <td>A data do serviço deve ser atualizada</td>
  </tr>
  <tr>
    <th align="left">Fluxo principal</th>
    <td>
      1. O sistema deve disponibilizar o chat para a conversa entre os atores, Prestador e Cliente.<br/>
      2. O Cliente e o Prestador utilizam o chat para escolher a data.<br/>
      3. O sistema deve disponibilizar uma opção para o Prestador escolher uma data.<br/>
      4. O Prestador deve informar a data definida.<br/>
      5. O sistema deve confirmar a data definida pelo Prestador.<br/>
      6. O sistema deve confirmar a data definida com o Cliente.<br/>
      7. O Cliente confirma a data.<br/>
      8. O sistema deve salvar a data marcada para este serviço.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">Fluxo Alternativo: <br/>Cliente não confirma a data</th>
    <td>
      A partir do passo 6 do fluxo principal:<br/>
      7. O sistema deve permitir o Cliente definir uma data<br/>
      8. O Cliente deve informar a data escolhida<br/>
      9. O sistema deve confirmar a data definida com o Cliente<br/>
      10. O sistema deve confirmar a data definida com o Prestador<br/>
      11. O sistema deve salvar a data marcada para este serviço<br/>
    </td>
  </tr>
  <tr>
    <th align="left">Fluxo Alternativo: <br/>O cliente e o prestador não utilizam o chat</th>
    <td>
      1. O sistema deve disponibilizar o chat para a conversa entre os atores, Prestador e Cliente.<br/>
      2. O sistema deve disponibilizar uma opção para o Prestador escolher uma data.<br/>
      3. O Prestador deve informar a data definida.<br/>
      4. O sistema deve confirmar a data definida pelo Prestador.<br/>
      5. O sistema deve confirmar a data definida com o Cliente.<br/>
      6. O Cliente confirma a data.<br/>
      7. O sistema deve salvar a data marcada para este serviço.<br/>
    </td>
  </tr>
</table>

<br/>

## UC04 - Efetuar pagamento
<table>
  <tr>
    <th align="left">Identificação</th>
    <td>UC04 - Efetuar pagamento</td>
  </tr>
  <tr>
    <th align="left">Função</th>
    <td>Pagar o serviço realizado</td>
  </tr>
  <tr>
    <th align="left">Atores</th>
    <td>Cliente</td>
  </tr>
  <tr>
    <th align="left">Pré-condição</th>
    <td>O serviço deve ter sido concluído</td>
  </tr>
  <tr>
    <th align="left">Pós-condição</th>
    <td>Atualizar a condição atual do serviço</td>
  </tr>
  <tr>
    <th align="left">Fluxo principal</th>
    <td>
      1. O sistema deve mostrar os serviços ativos do Cliente.<br/>
      2. O Cliente deve escolher o serviço que deseja pagar.<br/>
      3. O sistema deve permitir o cliente marcar o serviço como finalizado.<br/>
      4. O Cliente deve marcar o serviço como finalizado.<br/>
      5. O sistema deve mostrar as opções de pagamento.<br/>
      6. O Cliente deve escolher uma opção.<br/>
      7. O sistema deve permitir o pagamento.<br/>
      8. O Cliente deve pagar o serviço.<br/>
      9. O sistema valida as informações do pagamento.<br/>
      10. O sistema salva o serviço como pago e finalizado.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">Fluxo Exceção: <br/>Pagamento recusado</th>
    <td>
      A partir do passo 9: o sistema não valida as informações do pagamento.<br/>
      10. O sistema deve permitir o Cliente escolher novamente a opção de pagamento.<br/>
      11. O Cliente deve escolher uma opção.<br/>
      12. O sistema deve permitir o pagamento.<br/>
      13. O Cliente deve pagar o serviço.<br/>
      14. O sistema salva o serviço como pago e finalizado.<br/>
    </td>
  </tr>
</table>

<br/>

## UC05 - Avaliar serviço

<table>
  <tr>
    <th align="left">Identificação</th>
    <td>UC05 - Avaliar serviço</td>
  </tr>
  <tr>
    <th align="left">Função</th>
    <td>Avaliar o serviço realizado</td>
  </tr>
  <tr>
    <th align="left">Atores</th>
    <td>Cliente</td>
  </tr>
  <tr>
    <th align="left">Pré-condição</th>
    <td>O serviço deve ter sido concluído</td>
  </tr>
  <tr>
    <th align="left">Pós-condição</th>
    <td>Atualizar a avaliação média do Prestador</td>
  </tr>
  <tr>
    <th align="left">Fluxo principal</th>
    <td>
      1. O sistema deve mostrar os valores possíveis para a avaliação e disponibilizar um espaço para o comentário.<br/>
      2. O Cliente deve escolher um valor de avaliação e escrever um comentário.<br/>
      3. O sistema deve salvar a avaliação e o comentário relacionando com o Prestador do serviço.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">Fluxo Alternativo: <br/>Sem comentário</th>
    <td>
      1. O sistema deve mostrar os valores possíveis para a avaliação e disponibilizar um espaço para o comentário.<br/>
      2. O Cliente deve escolher um valor de avaliação e não escrever nenhum comentário.<br/>
      3. O sistema deve salvar apenas a avaliação relacionando com o Prestador do serviço.<br/>
    </td>
  </tr>
</table>

<br/>

## UC06 - Gerenciar conta cliente

<table>
  <tr>
    <th align="left">Identificação</th>
    <td>UC06 - Gerenciar conta cliente</td>
  </tr>
  <tr>
    <th align="left">Função</th>
    <td>Este caso de uso descreve as etapas necessárias para o cliente registrar, visualizar, atualizar e excluir sua conta. </td>
  </tr>
  <tr>
    <th align="left">Atores</th>
    <td>Cliente.</td>
  </tr>
  <tr>
    <th align="left">Pré-condição</th>
    <td></td>
  </tr>
  <tr>
    <th align="left">Pós-condição</th>
    <td>A lista de clientes será atualizada.</td>
  </tr>
  <tr>
    <th align="left">Fluxo principal: <br/>Registrar cliente</th>
    <td>
      1. O cliente seleciona a opção fazer cadastro.<br/>
      2. O sistema exibe um formulário de cadastro em branco.<br/>
      3. O cliente preenche o formulário.<br/>
      4. O sistema registra o cliente.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">Fluxo Alternativo: <br/>Atualizar conta do cliente</th>
    <td>
      1. O cliente se autentica como cliente.<br/>
      2. O cliente seleciona o seu perfil.<br/>
      3. O sistema exibe as informações do cliente.<br/>
      4. O cliente seleciona a opção editar.<br/>
      5. O sistema exibe um formulário com as informações já preenchidas.<br/>
      6. O cliente altera as informações necessárias.<br/>
      7. O sistema atualiza as informações do cliente.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">Fluxo Alternativo: <br/>Visualizar conta do cliente</th>
    <td>
      1. O cliente se autentica como cliente.<br/>
      2. O cliente seleciona o seu perfil.<br/>
      3. O sistema exibe as informações do cliente.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">Fluxo Alternativo: <br/>Excluir conta do cliente</th>
    <td>
      1. O cliente se autentica como cliente.<br/>
      2. O cliente seleciona o seu perfil.<br/>
      3. O sistema exibe as informações do cliente.<br/>
      4. O cliente seleciona a opção excluir conta.<br/>
      5. O sistema exibe uma mensagem de confirmação.<br/>
      6. O cliente confirma a ação.<br/>
      7. O sistema exclui a conta do cliente.<br/>
    </td>
  </tr>
</table>

<br/>

## UC07 - Gerenciar conta prestador

<table>
  <tr>
    <th align="left">Identificação</th>
    <td>UC06 - Gerenciar conta prestador</td>
  </tr>
  <tr>
    <th align="left">Função</th>
    <td>Este caso de uso descreve as etapas necessárias para o prestador registrar, visualizar, atualizar e excluir sua conta. </td>
  </tr>
  <tr>
    <th align="left">Atores</th>
    <td>Prestador.</td>
  </tr>
  <tr>
    <th align="left">Pré-condição</th>
    <td></td>
  </tr>
  <tr>
    <th align="left">Pós-condição</th>
    <td>A lista de prestadors será atualizada.</td>
  </tr>
  <tr>
    <th align="left">Fluxo principal: <br/>Registrar prestador</th>
    <td>
      1. O prestador seleciona a opção fazer cadastro.<br/>
      2. O sistema exibe um formulário de cadastro em branco.<br/>
      3. O prestador preenche o formulário.<br/>
      4. O sistema registra o prestador.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">Fluxo Alternativo: <br/>Atualizar conta do prestador</th>
    <td>
      1. O prestador se autentica como prestador.<br/>
      2. O prestador seleciona o seu perfil.<br/>
      3. O sistema exibe as informações do prestador.<br/>
      4. O prestador seleciona a opção editar.<br/>
      5. O sistema exibe um formulário com as informações já preenchidas.<br/>
      6. O prestador altera as informações necessárias.<br/>
      7. O sistema atualiza as informações do prestador.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">Fluxo Alternativo: <br/>Visualizar conta do prestador</th>
    <td>
      1. O prestador se autentica como prestador.<br/>
      2. O prestador seleciona o seu perfil.<br/>
      3. O sistema exibe as informações do prestador.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">Fluxo Alternativo: <br/>Excluir conta do prestador</th>
    <td>
      1. O prestador se autentica como prestador.<br/>
      2. O prestador seleciona o seu perfil.<br/>
      3. O sistema exibe as informações do prestador.<br/>
      4. O prestador seleciona a opção excluir conta.<br/>
      5. O sistema exibe uma mensagem de confirmação.<br/>
      6. O prestador confirma a ação.<br/>
      7. O sistema exclui a conta do prestador.<br/>
    </td>
  </tr>
</table>

<br/>

## UC08 - Aceitar prestador

<table>
  <tr>
    <th align="left">Identificação</th>
    <td>UC08 – Aceitar prestador</td>
  </tr>
  <tr>
    <th align="left">Função</th>
    <td>Este caso de uso descreve as etapas necessárias para o cliente aceitar o prestador para o serviço solicitado.</td>
  </tr>
  <tr>
    <th align="left">Atores</th>
    <td>Cliente.</td>
  </tr>
  <tr>
    <th align="left">Pré-condição</th>
    <td>O cliente deve ter realizado a solicitação de um serviço e um prestador deve ter aceito essa solicitação.</td>
  </tr>
  <tr>
    <th align="left">Pós-condição</th>
    <td>O prestador do serviço será atualizado.</td>
  </tr>
  <tr>
    <th align="left">Fluxo principal</th>
    <td>
      1. O cliente seleciona a opção ver solicitações.<br/>
      2. O sistema exibe as solicitações feitas pelo cliente.<br/>
      3. O cliente escolhe a solicitação desejada.<br/>
      4. O sistema exibe os prestadores que aceitaram a solicitação.<br/>
      5. O cliente aceita o prestador desejado.<br/>
      6. O sistema atualiza o prestador do serviço.<br/>
    </td>
  </tr>
</table>
