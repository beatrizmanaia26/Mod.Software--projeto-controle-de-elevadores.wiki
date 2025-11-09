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

* Link do git hub: https://github.com/beatrizmanaia26/Mod.Software--projeto-controle-de-elevadores
* Link do git hub2: https://github.com/beatrizmanaia26/Mod.Software--projeto-controle-de-elevadores.git
<br>

## [Link do Diagrama](https://app.diagrams.net/#G1BfGzxueMvoribYTxqfMfZauZOTn4dp7p#%7B%22pageId%22%3A%22HQ-xGOx1GyFmINNO73A_%22%7D)

<br>

## Apresentação do Problema: Projeto Controle de Elevadores

### 🧩 Apresentação do Problema

O projeto consiste em **modelar um sistema de controle de elevadores** para uma rede de hotéis, utilizando **UML (Unified Modeling Language)**.  
A proposta parte da necessidade de gerenciar múltiplos elevadores em diferentes unidades hoteleiras, garantindo **segurança, eficiência e controle centralizado**.

O sistema deverá permitir que todas as operações sejam geridas a partir de uma **Sala de Comando**, com **controle de acesso individualizado**, **registro de ações em logs auditáveis** e suporte a **configurações específicas de cada hotel**, como número de elevadores, andares atendidos e níveis de autorização dos usuários.

Além disso, o projeto deve considerar **situações de emergência**, **reconhecimento facial para andares VIP**, e **monitoramento em tempo real** do estado dos elevadores (posição, direção, carga, etc.).

<br>

### ⚙️ Requisitos

#### 🧠 Requisitos Funcionais

1. O controle dos elevadores deve ser centralizado em uma **Sala de Comando**.  
2. O sistema deve possuir **autenticação individualizada** com diferentes níveis de acesso (usuário comum e usuário master).  
3. Todas as ações devem ser **registradas em logs auditáveis**.  
4. O sistema deve gerenciar **chamadas externas** (botoeiras nos andares) e **internas** (seleção de andares no painel do elevador).  
5. Deve ser possível configurar o **número de elevadores por unidade** e os **andares atendidos por cada grupo de elevadores**.  
6. Em unidades com mais de 20 andares, os elevadores devem ser divididos em grupos (máximo de 12 andares por grupo).  
7. Andares VIP devem ter **acesso restrito via reconhecimento facial**, configurado no **check-in do hóspede**.  
8. Cada elevador deve possuir um **display interno** com informações de andar e paradas futuras.  
9. O lado externo deve exibir **indicadores de direção** e **andar atual**.  
10. Em caso de **incêndio**, todos os elevadores devem **descer ao térreo e abrir as portas automaticamente**.  
11. Em **outras emergências**, o elevador deve **ir ao andar mais próximo, abrir as portas, aguardar evacuação e permanecer parado**.  
12. O sistema deve monitorar a **carga máxima** do elevador e **interromper a operação** se for excedida.  
13. Exibir **data e hora do último login** de cada usuário controlador.  

#### ⚙️ Requisitos Não Funcionais

- O sistema deve ser **seguro**, com controle de autenticação e auditoria.  
- A **interface de gerenciamento** deve ser clara, intuitiva e responsiva.  
- O sistema deve permitir **configuração dinâmica** dos parâmetros de operação.  
- Deve garantir **alta disponibilidade** e **resposta rápida** a comandos de emergência.

<br>

## 📦 Entregas

As entregas do projeto devem seguir as etapas propostas pelo laboratório:
- [Diagrama de Caso de Uso](https://github.com/beatrizmanaia26/Mod.Software--projeto-controle-de-elevadores/wiki/1.-Detalhamento-do-Diagrama-de-Casos-de-Uso)
- [Diagrama de Classes](https://github.com/beatrizmanaia26/Mod.Software--projeto-controle-de-elevadores/wiki/2.-Diagrama-de-Classe)
- [Diagrama de Sequência](https://github.com/beatrizmanaia26/Mod.Software--projeto-controle-de-elevadores/wiki/3.-Diagrama-de-Sequ%C3%AAncia)
- [Diagrama de Estados](https://github.com/beatrizmanaia26/Mod.Software--projeto-controle-de-elevadores/wiki/4.-Diagrama-de-Estados)
- [Diagrama de Atividades](https://github.com/beatrizmanaia26/Mod.Software--projeto-controle-de-elevadores/wiki/5.-Diagrama-de-Atividade)
- [Diagrama de Componentes e Implementação](https://github.com/beatrizmanaia26/Mod.Software--projeto-controle-de-elevadores/wiki/6.-Diagrama-de-Componentes-e-Implanta%C3%A7%C3%A3o)