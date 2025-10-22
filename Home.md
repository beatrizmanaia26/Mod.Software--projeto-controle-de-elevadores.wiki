<div align="center">

# PROJETO 2 - GRUPO M (NOTURNO) 
## MODELAGEM DE SISTEMAS ORIENTADOS A OBJETOS   


</div>
<br>

## Introdução
Projeto criado por:
* [Beatriz Manaia](https://github.com/beatrizmanaia26) | RA: 22.125.060-8
* [Lucas Kerr](https://github.com/Adelgrin) | RA: 22.123.032-9
* [Marcela Nalesso](https://github.com/Marcela1204) | RA: 22.222.011-3

* Link do git hub: 
* Link do git hub2: 
<br>

## Apresentação do Problema: Sistema de Votação Eletrônica - UE

### 📖 Descrição
Sua empresa foi contratada para modelar um novo sistema para votação eletrônica,  
chamado **UE**, dividido em dois módulos: **de votação (UEv)** e **de gerenciamento (UEg)**.  

Como estratégia, cada equipe na empresa será responsável por desenvolver um módulo da UE.  

### 📌 Requisitos Iniciais
As informações disponibilizadas como requisitos iniciais são:

- Cada **UEg** deve suportar até **100 UEv** vinculados a ele.  
- Os **UEv** vinculados a um **UEg** devem ser cadastrados e validados.  
- As ações no **UEv** para o eleitor são:  
  - Confirmar número de inscrição  
  - Selecionar candidato  
  - Confirmar voto  
  - Selecionar candidato novamente  
  - Voto em branco  
  - Voto nulo  

- Cada **UEv** deve suportar eleições para até **8 cargos**.  

- O **UEg** deve:  
  - Totalizar a quantidade de votos por UEv  
  - Disponibilizar a lista de candidatos e de eleitores em cada UEv  

### 🧑‍🤝‍🧑 Candidatos
Os candidatos devem ser identificados por:  
- Cargo a que estão concorrendo  
- Nome  
- Apelido  
- Número  
- Fotografia  

> Todas estas informações devem ser idênticas a cada UEv e fornecidas pela respectiva UEg.  

### 🪪 Eleitores
Os eleitores são identificados por:  
- Número do documento  
- Nome  

> Opcionalmente, o eleitor pode possuir uma foto cadastrada.  

### 📊 Resultados
Os resultados devem ser apresentados em forma de **tabelas ou gráficos**, separados por UEv e totalizados.  
Também devem ser contabilizados:  
- Votos brancos  
- Votos nulos  
- Eleitores ausentes  

### 🔒 Segurança
- **UEv** e **UEg** devem assegurar a impossibilidade de que o mesmo eleitor vote duas vezes, na mesma UEv ou em UEv diferentes.  

### 🔌 Funcionamento
- Após autenticada e carregada pela **UEg**, uma **UEv** deve funcionar de forma **autônoma**, sem a necessidade de conexão com a UEg.  
- Apenas para o envio dos votos apurados a **UEv** deve solicitar uma nova comunicação.  

### 📢 Observação
Os requisitos apresentados devem ser detalhados pela sua empresa conforme as boas práticas de levantamento de requisitos.  
**Novos requisitos podem e devem ser inseridos nesta lista.**  


## Entregas
[1. Detalhamento do Diagrama de Casos de Uso](https://github.com/beatrizmanaia26/Mod.Software-proj-urna-eletronica/wiki/1.-Detalhamento-do-Diagrama-de-Casos-de-Uso)   

## Métodos