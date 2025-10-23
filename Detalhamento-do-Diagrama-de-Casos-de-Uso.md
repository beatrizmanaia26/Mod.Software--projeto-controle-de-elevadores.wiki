https://app.diagrams.net/#G1BfGzxueMvoribYTxqfMfZauZOTn4dp7p#%7B%22pageId%22%3A%22HQ-xGOx1GyFmINNO73A_%22%7D

# Diagrama de Casos de Uso

https://app.diagrams.net/#G1BfGzxueMvoribYTxqfMfZauZOTn4dp7p#%7B%22pageId%22%3A%22HQ-xGOx1GyFmINNO73A_%22%7D

-diagrama de classe: 
-sala de comando
  -atributo: logs
-usuarios (engloba normal e master)
  -atribuiro: niveis de autorizacao

atores:
-usuario master -> gerenciar usuarios
-usuario -> tem niveis de autorizacao
-sala de comando: gerencia\registra log das acoes

cadastro por reconhecimento??

------------------
cadastrar pra usar o elevador (master cadastra user normal)
-tipo 
usar elevador (apertar botoes)

-usuario--
caso 1: cadastro (nivel de autorizacao) (checkin)
fluxo principal: usuario normal
fluxo alternativo: user gerenciador

caso 2: usar elevador
fluxo alternativo: incendio, emergencia

--sala de controle

caso 3 gerenciar usuario

caso 4: configurar elevadores

<table border="1">
  <tr>
    <td><b>Identificação</b></td>
    <td>UC01 - Cadastrar Gerente</td>
  </tr>
  <tr>
    <td><b>Função</b></td>
    <td>Este caso de uso descreve o cadastro de gerente no sistema de hotéis.</td>
  </tr>
  <tr>
    <td><b>Atores</b></td>
    <td>Usuário Master</td>
  </tr>
  <tr>
    <td><b>Pré-condição</b></td>
    <td>Não há.</td>
  </tr>
  <tr>
    <td><b>Pós-condição</b></td>
    <td>
      1. Possibilitar o gerenciamento de elevadores.
    </td>
  </tr>
  <tr>
    <td><b>Fluxo principal</b></td>
    <td>
      Cadastro usuário cliente e gerenciador<br>
      1. Usuário fornece informações cadastro (nome, senha, telefoe, email, nível, nivel autorização);<br>
      2. Sistema armazena os dados do usuário.<br>
<br>
  
</td>
  </tr>
  <tr>
    <td><b>Fluxo Alternativo</b></td>
    <td>Não há.
    </td>
  </tr>
  <tr>
    <td><b>Fluxo Exceção</b></td>
    <td>
      1. Falha ao concluir cadastro<br>
      2. Banco de dados irresponsivo.<br>
    </td>
  </tr>
</table>


<table border="1">
  <tr>
    <td><b>Identificação</b></td>
    <td>UC02 - Cadastrar Cliente</td>
  </tr>
  <tr>
    <td><b>Função</b></td>
    <td>Este caso de uso descreve o cadastro de clientes no sistema de hotéis.</td>
  </tr>
  <tr>
    <td><b>Atores</b></td>
    <td>Usuário Gerente</td>
  </tr>
  <tr>
    <td><b>Pré-condição</b></td>
    <td>Não há.</td>
  </tr>
  <tr>
    <td><b>Pós-condição</b></td>
    <td>
      1. Possibilitar o uso de elevadores.
    </td>
  </tr>
  <tr>
    <td><b>Fluxo principal</b></td>
    <td>
      Cadastro usuário cliente e gerenciador<br>
      1. Usuário fornece informações de check in (nome, senha, telefoe, email, nível + captura do rosto, nivel autorização);<br>
      2. Sistema armazena os dados do usuário.<br>
<br>
  
</td>
  </tr>
  <tr>
    <td><b>Fluxo Alternativo</b></td>
    <td>Não há.
    </td>
  </tr>
  <tr>
    <td><b>Fluxo Exceção</b></td>
    <td>
      1. Falha ao concluir cadastro<br>
      2. Banco de dados irresponsivo.<br>
    </td>
  </tr>
</table>


<table border="1">
  <tr>
    <td><b>Identificação</b></td>
    <td>UC03 - Usar elevador</td>
  </tr>
  <tr>
    <td><b>Função</b></td>
    <td>Este caso de uso descreve o uso do elevador./td>
  </tr>
  <tr>
    <td><b>Atores</b></td>
    <td>Usuário Cliente</td>
  </tr>
  <tr>
    <td><b>Pré-condição</b></td>
    <td>Estar cadastrado</td>
  </tr>
  <tr>
    <td><b>Pós-condição</b></td>
    <td>
      1. Chegar a um andar.
    </td>
  </tr>
  <tr>
    <td><b>Fluxo principal</b></td>
    <td>
      1. Usuário(s) entra(m) no elevador;<br>
      2. Usuário seleciona o andar;<br>
      3. Elevador indica o sentido que vai seguir; <br>
      4. Elevador avança andares e mostra no display interno o andar que está;<br>
<br>
  
</td>
  </tr>
  <tr>
    <td><b>Fluxo Alternativo</b></td>
    <td>1. Andar VIP.<br>
      1. Usuário(s) entra(m) no elevador;<br>
      2. Usuário seleciona o andar vip que seja;<br>
      3. Elevador valida o usuario com a identificação facial <br>
      4. Elevador indica o sentido que vai seguir; <br>
      5. Elevador avança andares e mostra no display interno o andar que está;<br>
    </td>
  </tr>
  <tr>
    <td><b>Fluxo Exceção</b></td>
    <td>
      1. Excedeu limite de peso do elevador:<br>
        1. Usuário(s) entra(m) no elevador <br>
        2. Peso excedido
        3. Elevador emite um aviso e para o funcionamento até a situação ser regularizada.
      2. Incendio: <br>
        1. Sala de controle informa incêndio;<br>
        2. Elevador vai imediatamente para o térreo e abre as portas;<br>
      3. Outras emergências: <br>
         1. Sala de controle informa situações de emergência;<br>
         2. Elevador vai para o andar mais próximo, para e abre as portas <br>
         3. Após todos saírem,  portas fecham e elevador permanece parado<br>
    </td>
  </tr>
</table>

<table border="1">
  <tr>
    <td><b>Identificação</b></td>
    <td>UC04 - Gerenciar elevador </td>
  </tr>
  <tr>
    <td><b>Função</b></td>
    <td>Este caso de uso descreve o gerenciamento dos elevadores./td>
  </tr>
  <tr>
    <td><b>Atores</b></td>
    <td>Usuário Gerenciador, Sistema de controle</td>
  </tr>
  <tr>
    <td><b>Pré-condição</b></td>
    <td>Estar cadastrado</td>
  </tr>
  <tr>
    <td><b>Pós-condição</b></td>
    <td></td>
  </tr>
  <tr>
    <td><b>Fluxo principal</b></td>
    <td>
      1. Gerenciamento de disponibilidade:<br>
      1. Gerenciador loga no sistema.
      2. Gerenciador verifica a distribuição de elevadores por bloco de andares;<br>
      3. Gerenciador atribuir blocos de andar por rede de elevador no sistema; <br>
      4. Sistema salva as informações ajustadas;<br>
--------------------------------------------------------------------------------<br>
       2. Gerenciamento de incêndio/emergências:<br>
       1. Sistema de controle informa a situação de incêndio<br>
       2. Usuário gerenciador aciona os elevadores que devem entrar no modo incendio/emergência<br>
<br>
</td>
  </tr>
  <tr>
    <td><b>Fluxo Alternativo</b></td>
      1. Não há necessidade de distribuição.<br>
        1. A quantidade de elevador por bloco está dentro da norma<br>
  </tr>
  <tr>
    <td><b>Fluxo Exceção</b></td>
    <td>
      1. Sistema inválido;<br>
      2. Acionamento do modo incêndio/emergência falhou;<br>
    </td>
  </tr>
</table>

