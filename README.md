# Sistema de Reserva de Salas

## 1. Descrição do Problema

Organizações enfrentam dificuldades no gerenciamento de reservas de salas, resultando em conflitos de agendamento, subutilização de espaços e perda de produtividade.

A ausência de um sistema para verificar disponibilidade e realizar reservas gera desorganização entre os colaboradores.

## 2. Objetivo do Sistema

O sistema de gerenciamento de reservas de salas pode ser aplicável a diversos contextos, desde instituições de ensino, empresas, clinicas e espaços compartilhados.
Nesses casos, há necessidade de controlar a disponibilidade de salas, evitar conflitos de horário e garantir o uso adequado dos recursos.

O objetivo do sistema é cadastrar e gerenciar salas, verificar disponibilidade de salas em tempo real ,criar reservas com validação automática de conflitos de horários, cancelar reservas e buscar salas.

## 3. Estilo Arquitetural Adotado

**Arquitetura Monolítica em Camadas (Layered Architecture)**

O sistema foi desenvolvido seguindo o padrão de arquitetura em camadas, organizando o código em responsabilidades bem definidas:

Camada de Apresentação (Controller): Expõe endpoints REST;

Camada de Negócio (Service): Implementa regras de negócio e validações;

Camada de Persistência (Repository): Gerencia acesso ao banco de dados;

Camada de Modelo (Model): Define entidades do domínio;


Camada de Transferência (DTO): Objetos para comunicação entre camadas

## 4. Diagrama da Arquitetura

```
┌─────────────────────────────────────────────────────────────┐
│                         CLIENTE                             │
│              (Postman, Browser, Mobile App)                 │
└─────────────────────┬───────────────────────────────────────┘
                      │ HTTP/REST
                      ▼
┌─────────────────────────────────────────────────────────────┐
│                  CAMADA DE APRESENTAÇÃO                     │
│                       (Controllers)                         │
│  ┌──────────────────┐         ┌──────────────────┐         │
│  │ SalaController   │         │ ReservaController│         │
│  └──────────────────┘         └──────────────────┘         │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│                   CAMADA DE NEGÓCIO                         │
│                       (Services)                            │
│  ┌──────────────────┐         ┌──────────────────┐         │
│  │   SalaService    │◄────────┤ ReservaService   │         │
│  └──────────────────┘         └──────────────────┘         │
│         │                              │                    │
│         │  Validações e Regras         │                    │
│         │  de Negócio                  │                    │
└─────────┴──────────────────────────────┴───────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│                 CAMADA DE PERSISTÊNCIA                      │
│                      (Repositories)                         │
│  ┌──────────────────┐         ┌──────────────────┐         │
│  │ SalaRepository   │         │ReservaRepository │         │
│  └──────────────────┘         └──────────────────┘         │
└─────────────────────┬───────────────────────────────────────┘
                      │ JPA/Hibernate
                      ▼
┌─────────────────────────────────────────────────────────────┐
│                    BANCO DE DADOS                           │
│                      (H2 Database)                          │
│             ┌─────────┐      ┌──────────┐                  │
│             │  SALAS  │      │ RESERVAS │                  │
│             └─────────┘      └──────────┘                  │
└─────────────────────────────────────────────────────────────┘

FLUXO DE UMA REQUISIÇÃO:
═══════════════════════════

Cliente → Controller → Service → Repository → Banco de Dados
                                              
Banco de Dados → Repository → Service → Controller → Cliente
```

## 5. Justificativa das Decisões Arquiteturais

### Por que Arquitetura Monolítica?

Simplicidade: Menor complexidade técnica, facilidade de manutenção.

Desenvolvimento Ágil: Equipe pequena pode desenvolver e testar rapidamente.

Deploy Simplificado: Toda aplicação em um único processo facilita implantação.

Alta coesão: Cada camada possui uma responsabilidade.  

### Por que Separação em Camadas?

Mudanças em uma camada não afetam as outras.

Cada camada pode ser testada independentemente.

Alta Coesão porque cada camada tem responsabilidades claras e bem definidas.  

### Principais Decisões Técnicas

**1. Spring Boot como Framework**
- Configuração automática 
- Ecossistema maduro com ampla documentação
- Injeção de dependências simplifica gerenciamento de objetos

**2. JPA/Hibernate para Persistência**
- Abstração do SQL permite foco nas regras de negócio
- Portabilidade entre diferentes bancos de dados
- Queries automáticas baseadas em convenções de nomenclatura

**3. DTOs para Transferência de Dados**
- Desacoplamento entre camadas de apresentação e domínio
- Validação centralizada com Bean Validation
- Controle preciso sobre dados expostos na API

**4. H2 Database em Memória**
- Configuração zero para ambiente de desenvolvimento
- Perfeito para testes e demonstrações
- Console web integrado para inspeção de dados

**5. Soft Delete para Salas**
- Preserva histórico de reservas mesmo após desativação
- Permite reativação de salas sem perder dados
- Mantém integridade referencial no banco

### Trade-offs Considerados

**Escolhi Monolito ao invés de Microserviços porque:**
- ❌ Microserviços aumentariam complexidade operacional desnecessária
- ❌ Comunicação entre serviços adicionaria latência
- ❌ Sistema pequeno não justifica overhead de infraestrutura distribuída

**Escolhi Camadas ao invés de Hexagonal/Clean porque:**
- ✅ Arquitetura em camadas é mais simples para escopo do projeto
- ✅ Maior familiaridade com o padrão MVC/Layered
- ✅ Complexidade adicional de ports/adapters não traz benefícios significativos

## 6. Instruções para Execução do Projeto

### Pré-requisitos

- **Java 21** ou superior instalado
- **Maven** configurado (ou usar o wrapper `mvnw` incluído)
- **IDE** (IntelliJ IDEA, Eclipse, VS Code com extensão Java)
- **Postman** (opcional, para testar API)

### Passo a Passo

**1. Clone o repositório**
```bash
git clone <url-do-repositorio>
cd reserva-salas
```

**2. Execute a aplicação**

Via Maven Wrapper (Linux/Mac):
```bash
./mvnw spring-boot:run
```

Via Maven Wrapper (Windows):
```bash
mvnw.cmd spring-boot:run
```

Via IDE:
- Abra o projeto na IDE
- Execute a classe `ReservaSalasApplication.java`
- Ou pressione F5 (VS Code)

**3. Verifique se iniciou corretamente**

A aplicação estará disponível em: `http://localhost:8080`

Você verá no console:
```
========================================
Dados iniciais carregados com sucesso!
========================================
Salas criadas: 4 (3 ativas, 1 inativa)
Reservas criadas: 2
========================================
```

**4. Acesse o Console H2 (opcional)**

URL: `http://localhost:8080/h2-console`

Configurações de conexão:
- **JDBC URL**: `jdbc:h2:mem:reservasalasdb`
- **Username**: `sa`
- **Password**: (deixe em branco)

**5. Teste a API**

Listar salas ativas:
```bash
curl http://localhost:8080/api/salas
```
## 7. Integrante

ANA LUISA OTAVIO CASONI 

---

Este projeto foi desenvolvido para fins acadêmicos como parte do módulo de Introdução à Arquitetura de Software.