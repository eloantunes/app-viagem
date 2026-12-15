# ✈️ App-viagem [nome temporário]

> Monte roteiros de viagem personalizados com inteligência artificial: escolha destinos em cards, e receba um itinerário completo com horários, preços médios, permissões necessárias e mapa detalhado.

![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)
![Licença](https://img.shields.io/badge/licença-a%20definir-lightgrey)

---

## 📖 Sobre o projeto

O **[Nome do Projeto]** é um aplicativo web de planejamento de viagens. O usuário navega por **cards de destinos**, seleciona os que despertam seu interesse e, com base nas suas preferências, a IA gera um **roteiro completo e organizado por dia**, contendo informações práticas para a viagem.

### O problema

Planejar uma viagem exige consultar dezenas de fontes: blogs, mapas, sites oficiais, avaliações. As informações ficam espalhadas, desatualizadas ou difíceis de organizar em um itinerário viável.

### A solução

Centralizar tudo em um só lugar: descoberta de destinos, geração de roteiro com IA, informações práticas e mapa interativo, com possibilidade de exportar o resultado.

---

## ✨ Funcionalidades

### Versão inicial (MVP)

- [ ] **Seleção de destinos por cards**: navegação visual com foto, descrição curta e tags (praia, cultura, gastronomia, aventura etc.)
- [ ] **Preferências da viagem**: duração, orçamento, perfil de viajante, ritmo (tranquilo / moderado / intenso)
- [ ] **Geração de roteiro com IA**: itinerário dia a dia com sequência lógica de atividades
- [ ] **Informações relevantes por atividade**:
  - Horários de funcionamento
  - Preço médio / faixa de custo
  - Permissões, ingressos e reservas necessárias
  - Tempo estimado de visita e de deslocamento
  - Melhor época / dicas locais
- [ ] **Mapa interativo detalhado** com pontos, rotas e agrupamento por dia
- [ ] **Exportação** do roteiro (PDF, calendário `.ics`, entre outros)

### Roadmap futuro

- [ ] Contas de usuário e roteiros salvos
- [ ] Edição manual do roteiro (arrastar e soltar atividades)
- [ ] Ajuste do roteiro via chat com a IA ("troque o dia 2 por algo ao ar livre")
- [ ] Compartilhamento e planejamento colaborativo
- [ ] Modo offline / PWA
- [ ] Integração com reservas (hospedagem, voos, passeios)
- [ ] Previsão do tempo e alertas
- [ ] Suporte a múltiplos idiomas e moedas
- [ ] Aplicativo mobile

---

## 🧱 Stack tecnológica

> ⚠️ **Em definição.** As tecnologias abaixo são a proposta inicial e podem mudar.

| Camada | Tecnologia (proposta) |
| --- | --- |
| Frontend | Angular + TypeScript |
| Backend | Java + Spring Boot |
| Banco de dados | PostgreSQL |
| Cache | Redis |
| IA | A definir (LLM via API) |
| Mapas | A definir (Google Maps / Mapbox / Leaflet + OpenStreetMap) |
| Dados de lugares | A definir (ex.: Google Places API, OpenTripMap, Foursquare) |
| Exportação | A definir (PDF, ICS, GPX/KML, JSON) |
| Infraestrutura | Docker, CI/CD (GitHub Actions) |

---

## 🏗️ Arquitetura (visão geral)

```
┌──────────────┐      REST/JSON      ┌────────────────────┐
│   Angular    │ ──────────────────► │   API (Spring Boot)│
│   (webapp)   │ ◄────────────────── │                    │
└──────────────┘                     └─────────┬──────────┘
                                               │
                 ┌─────────────────────────────┼─────────────────────────────┐
                 ▼                             ▼                             ▼
          ┌─────────────┐             ┌────────────────┐            ┌────────────────┐
          │ Provedor IA │             │ APIs de lugares│            │ PostgreSQL     │
          │   (LLM)     │             │   e mapas      │            │ + Redis        │
          └─────────────┘             └────────────────┘            └────────────────┘
```

### Fluxo principal

1. O usuário seleciona destinos e define preferências.
2. O backend busca dados reais dos locais (horários, coordenadas, avaliações) em APIs de lugares.
3. Esses dados são enviados ao LLM como contexto para gerar o roteiro em **formato estruturado (JSON)**.
4. O backend valida a resposta, enriquece com tempos de deslocamento e retorna ao frontend.
5. O frontend renderiza o itinerário e o mapa; o usuário pode exportar.

### Decisões de design

- **IA com dados fundamentados**: o LLM organiza e justifica o roteiro, mas informações factuais (horários, preços, permissões) devem vir de fontes confiáveis sempre que possível, reduzindo "alucinações".
- **Saída estruturada**: a IA responde em JSON com schema definido, validado no backend.
- **Cache**: resultados de lugares e roteiros semelhantes são armazenados para reduzir custo e latência.
- **Arquitetura modular**: backend organizado em módulos (destinos, roteiros, IA, mapas, exportação) para facilitar uma futura divisão em serviços.

---

## 🚀 Como executar

> 🚧 Instruções serão adicionadas conforme o projeto avançar.

### Pré-requisitos

- Node.js (versão LTS) e npm
- Angular CLI
- JDK 21+
- Maven ou Gradle
- Docker (opcional, recomendado)

### Instalação

```bash
# Clone o repositório
git clone https://github.com/<seu-usuario>/<app-viagem>.git
cd <app-viagem>

# Frontend
cd frontend
npm install
ng serve

# Backend (em outro terminal)
cd backend
./mvnw spring-boot:run

---

## 📁 Estrutura de pastas (proposta)

```
.
├── frontend/          # Aplicação Angular
│   └── src/app/
│       ├── core/
│       ├── features/
│       │   ├── destinations/   # Cards de destinos
│       │   ├── itinerary/      # Roteiro gerado
│       │   └── map/            # Mapa interativo
│       └── shared/
├── backend/           # API Spring Boot
│   └── src/main/java/
│       ├── destinations/
│       ├── itinerary/
│       ├── ai/
│       ├── maps/
│       └── export/
├── docs/              # Documentação e decisões de arquitetura
├── docker-compose.yml
└── README.md
```

---

## 🗺️ Roadmap

| Fase | Objetivo | Status |
| --- | --- | --- |
| 0 | Definição de stack, modelos de IA e protótipo de telas | 🔄 Em andamento |
| 1 | Cards de destinos + preferências | ⏳ Planejado |
| 2 | Geração de roteiro com IA | ⏳ Planejado |
| 3 | Mapa e itinerário detalhado | ⏳ Planejado |
| 4 | Exportação | ⏳ Planejado |
| 5 | Contas de usuário, persistência e escala | ⏳ Planejado |

---

## 🤝 Contribuindo

Contribuições são bem-vindas! Para contribuir:

1. Faça um fork do projeto
2. Crie uma branch: `git checkout -b feature/minha-feature`
3. Commit suas mudanças: `git commit -m "feat: minha feature"`
4. Envie a branch: `git push origin feature/minha-feature`
5. Abra um Pull Request

---

## 📄 Licença

Licença ainda não definida. (Sugestões: MIT, Apache 2.0)

---

## 👤 Autor

Eloísa Antunes
[LinkedIn](https://linkedin.com/in/eloisa-antunes) · [GitHub](https://github.com/eloantunes)
