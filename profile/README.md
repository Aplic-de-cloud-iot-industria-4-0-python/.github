<div align="center">

<img src="https://avatars.githubusercontent.com/u/161894174?v=4&s=208" alt="Cloud IoT para Indústria 4.0" width="104" />

# Cloud IoT para Indústria 4.0

**Uma cafeteira de verdade ligada à nuvem, do relé ao assistente de voz.** Projeto final da disciplina Aplicação de Cloud IoT para Indústria 4.0 em Python, na Estácio Florianópolis: um Arduino GIGA R1 WiFi controla a cafeteira por relé e recebe comandos pela Arduino Cloud, por MQTT, por uma interface web e pela Alexa e Google Home.

[![Estácio](https://img.shields.io/badge/Est%C3%A1cio-Ind%C3%BAstria_4.0-0B3D91?style=for-the-badge)](https://github.com/ltd-estacio)
[![Placa](https://img.shields.io/badge/Placa-Arduino_GIGA_R1_WiFi-00878F?style=for-the-badge)](#arquitetura)
[![Protocolo](https://img.shields.io/badge/Protocolo-MQTT_%C2%B7_HTTP-660066?style=for-the-badge)](#arquitetura)
[![Relatório](https://img.shields.io/badge/Relat%C3%B3rio-LaTeX-008080?style=for-the-badge)](https://github.com/Aplic-de-cloud-iot-industria-4-0-python/projeto-final-iot-cloud)

[O projeto](#o-projeto) · [Arquitetura](#arquitetura) · [Como funciona](#como-funciona) · [Stack](#stack) · [Repositórios](#repositórios) · [Como reproduzir](#como-reproduzir)

</div>

---

### O projeto

A proposta da disciplina era sair do slide e ligar um equipamento real à nuvem. A escolha foi a cafeteira: um aparelho
simples, que todo mundo entende, mas que exige as mesmas peças de uma linha de produção conectada: sensor e atuador,
firmware, protocolo leve, nuvem, interface e integração com outros sistemas.

| Dispositivo | Nuvem e protocolo | Interfaces |
|---|---|---|
| Arduino GIGA R1 WiFi com relé que liga e desliga a cafeteira | Arduino Cloud com variáveis sincronizadas e dashboard | Interface web em PHP (CodeIgniter 4) com login e banco MySQL |
| Firmware em C++20 organizado com PlatformIO | Broker MQTT com tópicos de comando e de estado | Alexa e Google Home pela integração Sinric Pro |
| Circuito desenhado no Fritzing (protoboard e esquemático) | Requisições HTTP POST para quem não fala MQTT | Painel web que publica e assina os mesmos tópicos |

O relatório final, com pesquisa, custos, desenvolvimento e resultados, está escrito em LaTeX no repositório
[projeto-final-iot-cloud](https://github.com/Aplic-de-cloud-iot-industria-4-0-python/projeto-final-iot-cloud).

### Arquitetura

```mermaid
flowchart LR
  subgraph SG1["Usuário"]
    V["Alexa / Google Home"]
    W["Interface web<br/>PHP + CodeIgniter 4"]
    P["Painel MQTT"]
  end
  subgraph Nuvem
    S["Sinric Pro"]
    AC["Arduino Cloud"]
    B[("Broker MQTT")]
    DB[("MySQL")]
  end
  subgraph Bancada
    G["Arduino GIGA R1 WiFi<br/>firmware C++20"] --> R["Relé"] --> C["Cafeteira"]
  end
  V --> S --> G
  W -- "HTTP POST" --> G
  AC <--> G
  W --- DB
  P <--> B <--> G
```

### Como funciona

1. **Comando.** O usuário pede para ligar a cafeteira pela voz, pelo navegador ou pelo painel.
2. **Transporte.** O pedido chega à placa pela Arduino Cloud (variável sincronizada), por um tópico MQTT ou pela Sinric Pro.
3. **Ação.** O firmware aciona o relé e publica o novo estado no tópico de status.
4. **Retorno.** Interface web, painel e assistente de voz passam a mostrar o estado real da cafeteira, não o pedido.

### Stack

![Arduino](https://img.shields.io/badge/Arduino-00878F?style=flat-square&logo=arduino&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![PlatformIO](https://img.shields.io/badge/PlatformIO-F5822A?style=flat-square&logo=platformio&logoColor=white)
![Arduino Cloud](https://img.shields.io/badge/Arduino_Cloud-00878F?style=flat-square&logo=arduino&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white)
![Sinric Pro](https://img.shields.io/badge/Sinric_Pro-1E88E5?style=flat-square&logo=googlehome&logoColor=white)
![Alexa](https://img.shields.io/badge/Alexa-00CAFF?style=flat-square&logo=amazonalexa&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![CodeIgniter](https://img.shields.io/badge/CodeIgniter-EF4223?style=flat-square&logo=codeigniter&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Fritzing](https://img.shields.io/badge/Fritzing-CC0000?style=flat-square&logo=fritzing&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=flat-square&logo=latex&logoColor=white)

### Repositórios

#### Firmware e comunicação

| Repositório | O que tem | Acesso |
|---|---|---|
| [cafeiteira-embarcado](https://github.com/Aplic-de-cloud-iot-industria-4-0-python/cafeiteira-embarcado) | Código embarcado da cafeteira inteligente: sketch para Arduino GIGA R1 WiFi conectado à Arduino Cloud que liga e desliga a cafeteira por relé, parte do projeto de Cloud IoT para Indústria 4.0. | público |
| [cafeiteira-mqtt](https://github.com/Aplic-de-cloud-iot-industria-4-0-python/cafeiteira-mqtt) | Comunicação MQTT com Arduino GIGA R1 WiFi: publica e assina tópicos para ligar e desligar a cafeteira, com integração Sinric Pro (Alexa e Google Home), PlatformIO, firmware em C++20 e painel web. | público |

#### Interface e documentação

| Repositório | O que tem | Acesso |
|---|---|---|
| [interface-cafeteira](https://github.com/Aplic-de-cloud-iot-industria-4-0-python/interface-cafeteira) | Interface web para ligar e desligar a cafeteira inteligente por requisições HTTP POST: mini aplicação em PHP com CodeIgniter 4, banco MySQL, login e testes com PHPUnit. | público |
| [projeto-final-iot-cloud](https://github.com/Aplic-de-cloud-iot-industria-4-0-python/projeto-final-iot-cloud) | Projeto final de Aplicação de Cloud IoT para Indústria 4.0 em Python: documentação, pesquisa, desenvolvimento, custos, relatório final em LaTeX e código da cafeteira conectada com Arduino, MQTT e interface web. | público |

#### Ferramentas

| Repositório | O que tem | Acesso |
|---|---|---|
| [fritzing](https://github.com/Aplic-de-cloud-iot-industria-4-0-python/fritzing) | Cópia do Fritzing, software de automação de projeto eletrônico (EDA) para makers: protótipos em protoboard, esquemáticos e placas de circuito impresso, usado para desenhar os circuitos do projeto de Cloud IoT. | privado |

#### Continuação do projeto

| Repositório | O que tem | Acesso |
|---|---|---|
| [cafeteira-ia-iot](https://github.com/Aplic-de-cloud-iot-industria-4-0-python/cafeteira-ia-iot) | CoffeeAI Control: cafeteira com IoT, IA conversacional e interface web. O servidor Python recebe pedidos, consulta a IA (Dify) e publica comandos MQTT para o Arduino, com autenticação, SQLite, Docker e Mosquitto. | público |
| [cafeteira-mqtt-website](https://github.com/Aplic-de-cloud-iot-industria-4-0-python/cafeteira-mqtt-website) | Cafeteira com Arduino GIGA R1 WiFi controlada por MQTT, com site de controle: publica e assina tópicos para ligar e desligar o aparelho, com firmware em C++ no PlatformIO. | privado |

### Como reproduzir

| Peça | Observação |
|---|---|
| Arduino GIGA R1 WiFi | qualquer placa com Wi-Fi e suporte à Arduino Cloud serve com ajustes de pinos |
| Módulo relé 5 V | isolado; a cafeteira trabalha em tensão de rede, faça a ligação com cuidado e com a tomada desligada |
| Conta na Arduino Cloud | cria a "Thing" e a variável booleana da cafeteira |
| Broker MQTT | Mosquitto local ou um broker público para testes |
| Conta Sinric Pro (opcional) | para a integração com Alexa e Google Home |

Cada repositório traz o próprio README com o passo a passo: gravar o firmware, configurar tópicos e subir a interface web.

### Contato

[estevamsouza.com.br](https://estevamsouza.com.br) · [GitHub @estevam5s](https://github.com/estevam5s) · [contato@estevamsouza.com.br](mailto:contato@estevamsouza.com.br)

<sub>© Estevam Souza · Cloud IoT para Indústria 4.0</sub>
