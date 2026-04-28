# Sistema de Hospedagem Maraú — Spring Boot API

**Programação Modular · PUC Minas · Engenharia de Software**

## Pré-requisitos
- Java 17+
- Maven 3.8+
- MySQL 8+ (rodando em `localhost:3306`)

## Configuração
1. Crie o banco de dados (ou deixe o Spring criar automaticamente):
```sql
CREATE DATABASE hospedagem_marau;
```
2. Ajuste `src/main/resources/application.properties` com seu usuário/senha MySQL.

## Execução
```bash
mvn spring-boot:run
```
A API estará em `http://localhost:8080`.

---

## Endpoints da API

### Residências — `/api/residencias`
| Método | Rota | Descrição |
|--------|------|-----------|
| GET    | `/api/residencias` | Listar todas |
| GET    | `/api/residencias/{id}` | Buscar por ID |
| POST   | `/api/residencias` | Criar |
| PUT    | `/api/residencias/{id}` | Atualizar |
| DELETE | `/api/residencias/{id}` | Deletar |

**Body POST/PUT:**
```json
{
  "endereco": "Rua das Praias",
  "numero": "12",
  "bairro": "Centro",
  "cep": "45520-000",
  "telefone": "(73) 98800-1234",
  "email": "casa1@gmail.com"
}
```

### Quartos — `/api/quartos`
| Método | Rota | Descrição |
|--------|------|-----------|
| GET    | `/api/quartos/residencia/{id}` | Listar quartos de uma residência |
| GET    | `/api/quartos/residencia/{id}/disponiveis` | Listar quartos disponíveis |
| GET    | `/api/quartos/{id}` | Buscar por ID |
| GET    | `/api/quartos/{id}/valor-diaria` | Calcular valor da diária |
| POST   | `/api/quartos` | Criar quarto (via DTO) |
| DELETE | `/api/quartos/{id}` | Deletar |

**Body POST — Quarto Individual:**
```json
{
  "residenciaId": 1,
  "tipo": "INDIVIDUAL",
  "identificacao": "Quarto 01",
  "valorBase": 100.00,
  "possuiAr": true,
  "possuiHidro": false,
  "adicionalAr": 20.00,
  "adicionalHidro": 0,
  "quantidadeCamas": 3,
  "adicionalPorCama": 30.00
}
```

**Body POST — Quarto Duplo:**
```json
{
  "residenciaId": 1,
  "tipo": "DUPLO",
  "identificacao": "Quarto 02",
  "valorBase": 150.00,
  "possuiAr": true,
  "possuiHidro": true,
  "adicionalAr": 20.00,
  "adicionalHidro": 30.00,
  "tipoCama": "QUEEN",
  "taxaBerco": 40.00,
  "adicionalConforto": 50.00
}
```

**Body POST — Quarto Família:**
```json
{
  "residenciaId": 1,
  "tipo": "FAMILIA",
  "identificacao": "Quarto 03",
  "valorBase": 200.00,
  "possuiAr": true,
  "possuiHidro": true,
  "adicionalAr": 20.00,
  "adicionalHidro": 30.00,
  "camasSolteiro": 2,
  "camasCasal": 1,
  "camasQueenKing": 1,
  "quantidadeAmbientes": 3,
  "percentualPorHospede": 0.10
}
```

### Clientes — `/api/clientes`
| Método | Rota | Descrição |
|--------|------|-----------|
| GET    | `/api/clientes` | Listar todos |
| GET    | `/api/clientes/{id}` | Buscar por ID |
| GET    | `/api/clientes/cpf/{cpf}` | Buscar por CPF |
| POST   | `/api/clientes` | Criar |
| PUT    | `/api/clientes/{id}` | Atualizar |
| DELETE | `/api/clientes/{id}` | Deletar |

**Body POST:**
```json
{
  "nome": "Ana Silva",
  "cpf": "123.456.789-00",
  "endereco": "Rua A, 100 - São Paulo/SP",
  "telefone": "(11) 99000-1111",
  "email": "ana@email.com"
}
```

### Aluguéis — `/api/alugueis`
| Método | Rota | Descrição |
|--------|------|-----------|
| GET    | `/api/alugueis` | Listar todos |
| GET    | `/api/alugueis/{id}` | Buscar por ID |
| GET    | `/api/alugueis/residencia/{id}` | Histórico por residência |
| GET    | `/api/alugueis/cliente/{id}` | Histórico por cliente |
| POST   | `/api/alugueis` | Criar aluguel/reserva |
| PATCH  | `/api/alugueis/{id}/confirmar` | Confirmar (RESERVADO → ATIVO) |
| PATCH  | `/api/alugueis/{id}/encerrar` | Encerrar (ATIVO → ENCERRADO) |
| PATCH  | `/api/alugueis/{id}/cancelar` | Cancelar |
| GET    | `/api/alugueis/{id}/recibo` | Recibo formatado |

**Body POST:**
```json
{
  "residenciaId": 1,
  "quartoId": 2,
  "clienteId": 1,
  "dataEntrada": "2025-07-10T14:00:00",
  "dataSaida": "2025-07-14T12:00:00",
  "numHospedes": 2,
  "solicitarBerco": true
}
```

---

## Regras de Negócio Implementadas

### Cálculo de Diárias
- Diárias iniciam às 12h
- Entrada após 12h → conta como diária completa
- Saída após 12h → adiciona nova diária

### Cálculo de Valor por Tipo de Quarto

**Individual:** `valorBase + adicionalPorCama × (numCamas - 1) + ar + hidro`

**Duplo:** `valorBase + adicionalConforto + taxaBerco (se solicitado) + ar + hidro`

**Família:** `(valorBase + ar + hidro) × (1 + percentualPorHospede × numHospedes) × (1 - desconto)`
- Desconto: 5-6 hóspedes = 10%, 7-9 = 15%, 10+ = 20%

### Ciclo de Vida do Aluguel
```
RESERVADO → ATIVO → ENCERRADO
    ↓          ↓
 CANCELADO  CANCELADO (não permitido se já encerrado)
```
