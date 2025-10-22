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


