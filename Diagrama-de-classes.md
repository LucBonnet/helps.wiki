# Diagrama

![Diagrama de Classes](https://github.com/LucBonnet/helps/assets/36719698/cabe1cec-48e7-487f-b0f5-dbe97e1c94d4)

<br/>

# Especificações

<br/>

## Usuario
<table>
  <tr>
    <th align="left">
      Nome da Classe
    </th>
    <td>
      Usuario
    </td>
  </tr>
  <tr>
    <th align="left">
      Descrição
    </th>
    <td>
      Esta classe define informações referentes aos usuários em geral.
    </td>
  </tr>
  <tr>
    <th align="left">
      Atributos
    </th>
    <td>
      Seus atributos são:<br/>
      - <b>nome</b> (nome do usuário) do tipo String.<br/>
      - <b>senha</b> (senha do usuário) do tipo String.<br/>
      - <b>email</b> (e-mail do usuário) do tipo String.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">
      Métodos
    </th>
    <td>
       - <b>Registrar()</b>: responsável por instanciar um novo usuário.<br/> 
       - <b>Consultar()</b>: consulta todas as informações de um usuário.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">
      Associações
    </th>
    <td>
      Associação de Herança entre as classes Usuario, Cliente e Prestador. 
    </td>
  </tr>
</table>

<br/>

## Cliente

<table>
  <tr>
    <th align="left">
      Nome da Classe
    </th>
    <td>
      Cliente
    </td>
  </tr>
  <tr>
    <th align="left">
      Descrição
    </th>
    <td>
      Esta classe define informações referentes aos usuários que são clientes.
    </td>
  </tr>
  <tr>
    <th align="left">
      Atributos
    </th>
    <td>
      Seus atributos são: <br/>
      - <b>endereco</b> (endereço do cliente) do tipo String.
    </td>
  </tr>
  <tr>
    <th align="left">
      Métodos
    </th>
    <td>
    </td>
  </tr>
  <tr>
    <th align="left">
      Associações
    </th>
    <td>
      Associação de Herança entre as classes Cliente e Usuario.<br/><br/>Associação binária entre as classes Cliente e Proposta; isto significa que um cliente pode solicitar no mínimo nenhuma e no máximo muitas propostas, e uma proposta deve ser solicitada somente por um cliente.
    </td>
  </tr>
</table>

<br/>

## Prestador

<table>
  <tr>
    <th align="left">
      Nome da Classe
    </th>
    <td>
      Prestador
    </td>
  </tr>
  <tr>
    <th align="left">
      Descrição
    </th>
    <td>
      Esta classe define informações referentes aos usuários que são prestadores.
    </td>
  </tr>
  <tr>
    <th align="left">
      Atributos
    </th>
    <td>
      Seus atributos são: <br/>
      - <b>areasAtuacao</b> (áreas de atuação do prestador) do tipo String[], é uma lista de string que armazena as áreas em que um prestador atua.
    </td>
  </tr>
  <tr>
    <th align="left">
      Métodos
    </th>
    <td>
    </td>
  </tr>
  <tr>
    <th align="left">
      Associações
    </th>
    <td>
      Associação de Herança entre as classes Prestador e Usuario.<br/><br/>Associação binária entre as classes Prestador e Proposta; isto significa que um prestador pode receber no mínimo nenhuma e no máximo muitas propostas, e uma proposta deve ser recebida somente por um prestador.
    </td>
  </tr>
</table>

<br/>

## Proposta

<table>
  <tr>
    <th align="left">
      Nome da Classe
    </th>
    <td>
      Proposta
    </td>
  </tr>
  <tr>
    <th align="left">
      Descrição
    </th>
    <td>
      Esta classe define informações referentes às propostas.
    </td>
  </tr>
  <tr>
    <th align="left">
      Atributos
    </th>
    <td>
      Seus atributos são: <br/>
      - <b>areaAtuacaoProposta</b> (área de atuação do serviço proposto) do tipo String.<br/>
      - <b>valor</b> (valor do serviço à ser feito) do tipo decimal.<br/>
      - <b>descricao</b> (breve descrição com no máximo 200 caracteres do serviço proposto) do tipo String.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">
      Métodos
    </th>
    <td>
     - <b>RegistrarProposta()</b>: responsável por instanciar uma nova proposta.<br/>
     - <b>AceitarPrestador()</b>: responsável pela aceitação do prestador por parte do cliente, gerando um serviço. Retorna um valor booleano que representa a aceitação do prestador.<br/>
     - <b>AceitarProposta()</b>: responsável pela aceitação da proposta por parte do prestador.<br/>
     - <b>RegistrarValor()</b>: responsável por registrar o valor da proposta, definido pelo prestador.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">
      Associações
    </th>
    <td>
      Associação binária entre as classes Proposta e Cliente; isto significa que uma proposta deve ser solicitada somente por um cliente, e um cliente pode solicitar no mínimo nenhuma e no máximo muitas propostas.<br/><br/>
Associação binária entre as classes Proposta e Prestador; isto significa que uma proposta deve ser recebida somente por um prestador, e um prestador pode receber no mínimo nenhuma e no máximo muitas propostas.
<br/><br/>
Associação binária de composição entre as classes Proposta (todo) e Servico (parte); isto significa que uma proposta se torna no mínimo nenhum e no máximo um serviço, e um serviço é o resultado de somente uma proposta.
    </td>
  </tr>
</table>

<br/>

## Servico

<table>
  <tr>
    <th align="left">
      Nome da Classe
    </th>
    <td>
      Servico
    </td>
  </tr>
  <tr>
    <th align="left">
      Descrição
    </th>
    <td>
      Esta classe define informações referentes aos serviços.
    </td>
  </tr>
  <tr>
    <th align="left">
      Atributos
    </th>
    <td>
      Seus atributos são: <br/>
      - <b>codigoServico</b> (número de identificação do serviço) do tipo String.<br/>
      - <b>detalhes</b> (descrição detalhada do serviço à ser feito) do tipo String.<br/>
      - <b>estado</b> (estado atual do serviço) do tipo Boolean, que define se um serviço está em andamento (verdadeiro) ou já foi finalizado (falso).<br/>
    </td>
  </tr>
  <tr>
    <th align="left">
      Métodos
    </th>
    <td>
     - <b>RegistrarServico()</b>: responsável por instanciar um novo serviço.<br/>
     - <b>DetalharServico()</b>: responsável por registrar os detalhes do serviço, por parte do cliente.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">
      Associações
    </th>
    <td>
      Associação binária de composição entre as classes Servico (todo) e Agendamento (parte); isto significa que um serviço deve marcar somente um agendamento, e um agendamento deve ser marcado por somente um serviço.
<br/><br/>
Associação binária de composição entre as classes Servico (todo) e Avaliacao (parte); isto significa que um serviço possui somente uma avaliação, e uma avaliação deve ser somente de um serviço.
<br/><br/>
Associação binária de composição entre as classes Servico (parte) e Proposta (todo); isto significa que um serviço é o resultado de somente uma proposta, e uma proposta se torna no mínimo nenhum e no máximo um serviço.
<br/><br/>
Associação binária de composição entre as classes Servico (todo) e Pagamento (parte); isto significa que um serviço possui somente um pagamento, e um pagamento deve ser somente de um serviço.
    </td>
  </tr>
</table>

<br/>

## Pagamento

<table>
  <tr>
    <th align="left">
      Nome da Classe
    </th>
    <td>
      Pagamento
    </td>
  </tr>
  <tr>
    <th align="left">
      Descrição
    </th>
    <td>
      Esta classe define informações referentes ao pagamento do serviço.
    </td>
  </tr>
  <tr>
    <th align="left">
      Atributos
    </th>
    <td>
      Seus atributos são: <br/>
      - <b>tipoPagamento </b> (tipo do pagamento) do tipo String.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">
      Métodos
    </th>
    <td>
     - <b>RealizarPagamento()</b>: responsável pelo pagamento do serviço por parte do cliente.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">
      Associações
    </th>
    <td>
      Associação binária de composição entre as classes Servico (todo) e Pagamento (parte); isto significa que um serviço possui somente um pagamento, e um pagamento deve ser somente de um serviço.
    </td>
  </tr>
</table>

<br/>

## Avaliacao

<table>
  <tr>
    <th align="left">
      Nome da Classe
    </th>
    <td>
      Avaliacao
    </td>
  </tr>
  <tr>
    <th align="left">
      Descrição
    </th>
    <td>
      Esta classe define informações referentes à avaliação do serviço.
    </td>
  </tr>
  <tr>
    <th align="left">
      Atributos
    </th>
    <td>
      Seus atributos são: <br/>
      - <b>nota</b> (nota do serviço) do tipo decimal.<br/>
      - <b>comentario</b> (comentário sobre a execução do serviço) do tipo String.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">
      Métodos
    </th>
    <td>
     - <b>RegistrarAvaliacao()</b>: responsável por instanciar uma nova avaliação de um serviço.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">
      Associações
    </th>
    <td>
      Associação binária de composição entre as classes Servico (todo) e Avaliacao (parte); isto significa que um serviço possui somente uma avaliação, e uma avaliação deve ser somente de um serviço.
    </td>
  </tr>
</table>

<br/>

## Agendamento

<table>
  <tr>
    <th align="left">
      Nome da Classe
    </th>
    <td>
      Agendamento
    </td>
  </tr>
  <tr>
    <th align="left">
      Descrição
    </th>
    <td>
      Esta classe define informações referentes ao agendamento do serviço.
    </td>
  </tr>
  <tr>
    <th align="left">
      Atributos
    </th>
    <td>
      Seus atributos são: <br/>
      - <b>data</b> (data do serviço) do tipo Date.<br/>
      - <b>horario</b> (horário em que o serviço será realizado) do tipo Time.<br/>
      - <b>confirmacao</b> (confirmação da data proposta pelo prestador, por parte do cliente) do tipo String.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">
      Métodos
    </th>
    <td>
     - <b>MarcarVisita()</b>: responsável por instanciar um novo agendamento de um serviço.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">
      Associações
    </th>
    <td>
     Associação binária de composição entre as classes Servico (todo) e Agendamento (parte); isto significa que um serviço deve marcar somente um agendamento, e um agendamento deve ser marcado por somente um serviço.
    </td>
  </tr>
</table>

<br/>

## Diagrama de Objetos

![image](https://github.com/LucBonnet/helps/assets/119543842/e3c691ea-9c44-4d3f-89ac-fcdece45dd8d)
