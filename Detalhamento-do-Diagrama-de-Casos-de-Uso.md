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
    <td>UC01 - Cadastrar</td>
  </tr>
  <tr>
    <td><b>Função</b></td>
    <td>Este caso de uso descreve o cadastro de pessoas no sistema de hotéis.</td>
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
      1. Possibilitar o uso ou gerenciamento de elevadores.
    </td>
  </tr>
  <tr>
    <td><b>Fluxo principal</b></td>
    <td>
      Cadastro usuário cliente <br>
      1. Usuário fornece informações de check in (nome, senha, nível + captura do rosto);<br>
      2. Sistema armazena os dados do usuário. <br>
<br>
      Cadastro usuário gerenciador <br>
      1. Usuário fornece informações de cadastro ()<br>
      2. Sistema armazena os dados do usuário.<br>

</td>
  </tr>
  <tr>
    <td><b>Fluxo Alternativo</b></td>
    <td>
      1. Caso alguma urna ainda não tenha transmitido votos, o sistema aguarda a recepção ou solicita intervenção administrativa;<br>
      2. Caso haja inconsistências nos dados, o sistema é notificado para validação manual antes da finalização.
    </td>
  </tr>
  <tr>
    <td><b>Fluxo Exceção</b></td>
    <td>
      1. Falha na comunicação com as urnas impede o encerramento automático do processo;<br>
      2. Erros de integridade nos dados de votos impossibilitam a consolidação, exigindo uma auditoria.
    </td>
  </tr>
</table>


