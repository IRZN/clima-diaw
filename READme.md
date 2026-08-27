```
# 🌤️ Clima API - PUC Minas
# Alunos:
# Iury Emanuel Alves da Silva
# Sofia Vassallo de Andrade

API REST desenvolvida em **Java** com **Spring Boot** para consulta de dados meteorológicos em tempo real e previsões, integrando-se à API externa [Open-Meteo](https://open-meteo.com/).

---

## 📌 Sumário

- [Visão Geral](#-visão-geral)
- [Tecnologias Utilizadas](#-tecnologias-utilizadas)
- [Arquitetura e Estrutura do Projeto](#-arquitetura-e-estrutura-do-projeto)
- [Configuração e Propriedades](#-configuração-e-propriedades)
- [Como Executar o Projeto](#-como-executar-o-projeto)
- [Endpoints da API](#-endpoints-da-api)
- [Tratamento de Exceções](#-tratamento-de-exceções)
- [Execução dos Testes](#-execução-dos-testes)

---

## 🔬 Visão Geral

A **Clima API** fornece informações detalhadas sobre as condições meteorológicas de localidades configuradas (como temperatura, umidade, velocidade e direção do vento, além da interpretação do código do tempo WMO). A aplicação consome dados da API pública Open-Meteo, realiza a formatação e tratamento adequado dos dados e disponibiliza um endpoint amigável para os clientes.

---

## 🛠️ Tecnologias Utilizadas

- **Java 17+**
- **Spring Boot 3.x**
  - Spring Web (`RestClient`)
  - Spring Boot Configuration Processor
- **Lombok** (para redução de código boilerplate)
- **JUnit 5 / Mockito** (para testes unitários e de integração)
- **Maven** (gerenciador de dependências e build)

---

## 📂 Arquitetura e Estrutura do Projeto

clima-api-projeto/
├── src/
│   ├── main/
│   │   ├── java/br/pucminas/clima/
│   │   │   ├── ClimaApiApplication.java
│   │   │   ├── client/
│   │   │   │   └── OpenMeteoClient.java
│   │   │   ├── config/
│   │   │   │   ├── CidadeProperties.java
│   │   │   │   ├── OpenMeteoProperties.java
│   │   │   │   └── RestClientConfig.java
│   │   │   ├── controller/
│   │   │   │   └── ClimaController.java
│   │   │   ├── dto/
│   │   │   │   ├── ClimaResponse.java
│   │   │   │   ├── ErroResponse.java
│   │   │   │   └── OpenMeteoResponse.java
│   │   │   ├── exception/
│   │   │   │   ├── ApiExternaException.java
│   │   │   │   ├── DadosIndisponiveisException.java
│   │   │   │   └── GlobalExceptionHandler.java
│   │   │   ├── service/
│   │   │   │   └── ClimaService.java
│   │   │   └── util/
│   │   │       ├── CodigoTempoUtil.java
│   │   │       └── DirecaoVentoUtil.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
│       └── java/br/pucminas/clima/
│           ├── service/
│           │   └── ClimaServiceTest.java
│           └── util/
│               └── UtilitariosTest.java
├── GUIA_PROJETO.md
├── pom.xml
└── README.md

---

## ⚙️ Configuração e Propriedades

As configurações padrão do sistema encontram-se em `src/main/resources/application.properties`:

server.port=8080

# Configurações da API Open-Meteo
openmeteo.url=https://api.open-meteo.com/v1/forecast

# Configurações padrão de localização
cidade.latitude=-19.9208
cidade.longitude=-43.9378
cidade.nome=Belo Horizonte

---

## 🚀 Como Executar o Projeto

### Pré-requisitos
- JDK 17 ou superior instalado
- Apache Maven instalado (ou utilizar o wrapper `./mvnw`)

### Passos para execução

1. **Clonar o repositório:**
   git clone <URL_DO_REPOSITORIO>
   cd clima-api-projeto

2. **Compilar a aplicação:**
   mvn clean install

3. **Iniciar a aplicação:**
   mvn spring-boot:run

A API estará disponível em `http://localhost:8080`.

---

## 📡 Endpoints da API

### 1. Obter Dados do Clima Atual
Retorna as informações climáticas consolidadas e traduzidas para a localização configurada.

- **URL:** `/api/clima` ou `/clima`
- **Método:** `GET`
- **Exemplo de Resposta (`200 OK`):**

{
  "localizacao": {
    "nome": "Belo Horizonte",
    "latitude": -19.9208,
    "longitude": -43.9378
  },
  "temperatura": {
    "atual": 24.5,
    "maxima": 28.0,
    "minima": 18.2,
    "unidade": "°C"
  },
  "umidade": {
    "relativa": 65,
    "unidade": "%"
  },
  "vento": {
    "velocidade": 12.4,
    "direcaoGraus": 90,
    "direcaoCardinal": "Leste (E)"
  },
  "condicao": {
    "codigo": 1,
    "descricao": "Predominantemente Ensolarado / Parcialmente Nublado"
  }
}

---

## 🛑 Tratamento de Exceções

A aplicação conta com um manipulador global de exceções (`GlobalExceptionHandler`) que captura erros específicos e retorna respostas padronizadas em JSON (`ErroResponse`):

- **`ApiExternaException` (HTTP 502 Bad Gateway / 503 Service Unavailable):** Lançada quando a API Open-Meteo está fora do ar ou retorna erro de comunicação.
- **`DadosIndisponiveisException` (HTTP 404 Not Found / 500 Internal Error):** Lançada quando os dados solicitados não puderem ser processados/encontrados.

**Exemplo de Resposta de Erro:**
{
  "timestamp": "2026-08-26T23:44:00",
  "status": 502,
  "erro": "Bad Gateway",
  "mensagem": "Falha ao comunicar com o serviço meteorológico externo."
}

---

## 🧪 Execução dos Testes

Para executar a suíte completa de testes unitários:

mvn test

Os testes cobrem:
- Mapeamento e tradução dos códigos WMO (`CodigoTempoUtil`).
- Conversão de graus em direção cardinal do vento (`DirecaoVentoUtil`).
- Lógica de negócio do serviço principal (`ClimaServiceTest`).

```