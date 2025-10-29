# Learning Canvas

> Plataforma de aprendizagem visual com IA - Explore conceitos de forma interativa usando inteligência artificial local

Learning Canvas é uma ferramenta educacional inovadora que combina visualização interativa com inteligência artificial para criar experiências de aprendizagem dinâmicas e personalizadas. Utilizando o Ollama como motor de IA local, oferece privacidade total e controlo completo sobre os seus dados.

## Índice

- [Características](#características)
- [Pré-requisitos](#pré-requisitos)
- [Instalação](#instalação)
- [Configuração](#configuração)
- [Início Rápido](#início-rápido)
- [Funcionalidades](#funcionalidades)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [API Endpoints](#api-endpoints)
- [Desenvolvimento](#desenvolvimento)
- [Troubleshooting](#troubleshooting)
- [Contribuir](#contribuir)
- [Licença](#licença)

## Características

### 🎨 Canvas Visual Interativo
- **Nós Arrastáveis**: Organize conceitos livremente no espaço 2D
- **Conexões Visuais**: Visualize relações entre diferentes tópicos
- **Zoom e Pan**: Navegue facilmente por mapas de conhecimento complexos
- **Interface Responsiva**: Design moderno e adaptável

### 🤖 Inteligência Artificial Local
- **100% Local**: Nenhum dado enviado para servidores externos
- **Privacidade Total**: Controlo completo sobre informações sensíveis
- **Sem Custos de API**: Utilize modelos de IA gratuitamente
- **Ollama Integration**: Suporte para múltiplos modelos (Llama, Mistral, etc.)

### 📚 Ferramentas de Aprendizagem
- **Explicação de Conceitos**: IA explica qualquer tópico de forma clara
- **Geração de Subtópicos**: Expanda automaticamente conceitos complexos
- **Criação de Quizzes**: Teste conhecimentos com perguntas geradas pela IA
- **Diagramas Estruturais**: Visualize hierarquias e relações
- **Resumos Inteligentes**: Condense textos longos em pontos principais

### 💾 Gestão de Sessões
- **Auto-Save**: Guarda automaticamente o progresso
- **Exportar/Importar**: Partilhe ou backup dos seus mapas de conhecimento
- **Histórico**: Rastreie tópicos explorados
- **Estatísticas**: Monitore nós criados e conexões estabelecidas

## Pré-requisitos

Antes de começar, certifique-se que tem instalado:

- **Node.js** 16 ou superior
- **npm** ou **yarn**
- **Ollama** (para funcionalidade de IA)

### Instalar Ollama

#### macOS e Linux

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

#### Windows

Descarregue o instalador em [ollama.com/download](https://ollama.com/download)

### Descarregar Modelo de IA

Após instalar o Ollama, descarregue um modelo:

```bash
# Modelo recomendado (rápido e eficiente)
ollama pull llama3.2:1b

# Alternativas
ollama pull llama2
ollama pull mistral
ollama pull codellama
```

## Instalação

### 1. Clonar o Repositório

```bash
git clone https://github.com/seu-usuario/learning-canvas.git
cd learning-canvas
```

### 2. Instalar Dependências do Backend

```bash
cd backend
npm install
```

### 3. Configurar Variáveis de Ambiente

Crie um ficheiro `.env` no diretório `backend`:

```bash
cp .env.example .env
```

Edite o `.env` conforme necessário:

```env
PORT=3003
OLLAMA_URL=http://localhost:11434
OLLAMA_MODEL=llama3.2:1b
NODE_ENV=development
```

### 4. Iniciar o Servidor Backend

```bash
npm start
```

O servidor estará disponível em `http://localhost:3003`

### 5. Abrir o Frontend

Opção A - Abrir diretamente:
```bash
cd ../frontend
# Abra index.html no seu navegador
```

Opção B - Usar servidor local:
```bash
cd ../frontend
npx serve .
```

O frontend estará disponível em `http://localhost:3000` (ou porta indicada)

## Configuração

### Backend

O backend pode ser configurado através do ficheiro `.env`:

| Variável | Descrição | Padrão |
|----------|-----------|--------|
| `PORT` | Porta do servidor Express | `3003` |
| `OLLAMA_URL` | URL do servidor Ollama | `http://localhost:11434` |
| `OLLAMA_MODEL` | Modelo de IA a utilizar | `llama3.2:1b` |
| `NODE_ENV` | Ambiente de execução | `development` |

### Frontend

O frontend conecta-se ao backend através de `frontend/js/api.js`:

```javascript
const API_BASE_URL = 'http://localhost:3003';
```

Ajuste esta variável se alterar a porta do backend.

## Início Rápido

### 1. Iniciar Ollama

Certifique-se que o Ollama está em execução:

```bash
ollama serve
```

### 2. Verificar Saúde do Sistema

```bash
curl http://localhost:3003/health
```

Resposta esperada:
```json
{
  "status": "ok",
  "timestamp": "2024-01-15T10:30:00.000Z"
}
```

### 3. Explorar um Conceito

Abra o frontend no navegador e:

1. Digite um tópico no campo de entrada (ex: "Inteligência Artificial")
2. Clique em "Explorar" ou pressione Enter
3. A IA gerará uma explicação detalhada
4. Explore funcionalidades adicionais através dos botões de ferramentas

### 4. Criar Mapa de Conhecimento

- **Adicionar Subtópicos**: Clique no botão "+" de qualquer nó
- **Mover Nós**: Arraste pela barra superior do nó
- **Criar Quiz**: Use a ferramenta "Quiz" na barra lateral
- **Gerar Diagrama**: Use a ferramenta "Diagrama"
- **Resumir Texto**: Cole texto na ferramenta "Resumir"

## Funcionalidades

### Explorar Conceitos

```bash
POST /api/explain
Content-Type: application/json

{
  "concept": "Fotossíntese"
}
```

A IA fornece uma explicação estruturada e educativa do conceito.

### Gerar Subtópicos

```bash
POST /api/subtopics
Content-Type: application/json

{
  "topic": "Programação Web"
}
```

Expande automaticamente o tópico em 4-6 subtópicos relacionados.

### Criar Quizzes

```bash
POST /api/quiz
Content-Type: application/json

{
  "topic": "História de Portugal"
}
```

Gera um quiz completo com:
- 5 perguntas variadas
- Múltipla escolha, verdadeiro/falso, resposta curta
- Respostas detalhadas e explicativas

### Gerar Diagramas

```bash
POST /api/diagram
Content-Type: application/json

{
  "topic": "Arquitetura de Software"
}
```

Cria diagramas estruturais hierárquicos mostrando relações e componentes.

### Resumir Textos

```bash
POST /api/summarize
Content-Type: application/json

{
  "text": "Texto longo a resumir..."
}
```

Condensa o texto mantendo informações essenciais.

## Estrutura do Projeto

```
learning-canvas/
├── backend/
│   ├── src/
│   │   ├── config/
│   │   │   └── config.js          # Configurações centralizadas
│   │   ├── services/
│   │   │   ├── ollamaService.js   # Integração com Ollama
│   │   │   └── learningService.js # Lógica de sessões
│   │   └── server.js              # Servidor Express principal
│   ├── package.json
│   ├── package-lock.json
│   └── .env                       # Variáveis de ambiente
│
├── frontend/
│   ├── css/
│   │   └── main.css              # Estilos principais
│   ├── js/
│   │   ├── api.js                # Cliente API
│   │   ├── canvas.js             # Gestão do canvas
│   │   ├── visualizer.js         # Componentes visuais
│   │   └── app.js                # Lógica principal
│   └── index.html                # Página principal
│
└── README.md
```

### Backend - Componentes Principais

#### config.js
Configurações centralizadas do sistema incluindo:
- Porta do servidor
- URL e modelo do Ollama
- Configurações de CORS
- Timeouts e limites

#### ollamaService.js
Interface com o Ollama para:
- Geração de texto
- Explicação de conceitos
- Criação de subtópicos
- Resumos e análises

#### learningService.js
Gestão de sessões e dados:
- Criar e gerir sessões de utilizador
- Armazenar nós e conexões
- Consultar histórico

#### server.js
Servidor Express com endpoints REST para todas as funcionalidades.

### Frontend - Componentes Principais

#### api.js
Cliente API com:
- Chamadas HTTP para backend
- Tratamento de erros
- Timeouts configuráveis
- Prompts otimizados para IA

#### canvas.js
Gestão do canvas interativo:
- Sistema de drag & drop avançado
- Criação e manipulação de nós
- Desenho de conexões com SVG
- Zoom e pan suaves

#### visualizer.js
Componentes de visualização:
- Histórico de tópicos
- Modais para quizzes e diagramas
- Formatação de conteúdo
- Estatísticas

#### app.js
Orquestração geral:
- Event handlers
- Fluxo de trabalho
- Estado da aplicação
- Integração de componentes

## API Endpoints

### Health Check

```http
GET /health
```

Verifica o estado do servidor.

**Resposta:**
```json
{
  "status": "ok",
  "timestamp": "2024-01-15T10:30:00.000Z"
}
```

### Criar Sessão

```http
POST /api/session
```

Cria uma nova sessão de utilizador.

**Resposta:**
```json
{
  "sessionId": "1705315800000"
}
```

### Explicar Conceito

```http
POST /api/explain
Content-Type: application/json

{
  "concept": "Machine Learning"
}
```

**Resposta:**
```json
{
  "concept": "Machine Learning",
  "explanation": "Machine Learning é um subcampo da inteligência artificial..."
}
```

### Gerar Subtópicos

```http
POST /api/subtopics
Content-Type: application/json

{
  "topic": "JavaScript"
}
```

**Resposta:**
```json
{
  "topic": "JavaScript",
  "subtopics": [
    "Fundamentos da Linguagem",
    "DOM Manipulation",
    "Async/Await",
    "Frameworks Modernos"
  ]
}
```

### Criar Resumo

```http
POST /api/summarize
Content-Type: application/json

{
  "text": "Texto longo a ser resumido..."
}
```

**Resposta:**
```json
{
  "summary": "Resumo conciso do texto..."
}
```

### Adicionar Nó à Sessão

```http
POST /api/session/:sessionId/node
Content-Type: application/json

{
  "title": "Novo Conceito",
  "content": "Descrição do conceito",
  "type": "concept"
}
```

### Obter Sessão

```http
GET /api/session/:sessionId
```

Retorna todos os dados da sessão incluindo nós e conexões.

## Desenvolvimento

### Executar em Modo de Desenvolvimento

Backend com hot-reload:
```bash
cd backend
npm run dev
```

Frontend com Live Server (VS Code):
1. Instale a extensão "Live Server"
2. Clique direito em `index.html`
3. Selecione "Open with Live Server"

### Estrutura de Código

#### Criar Novo Endpoint

1. Adicione a rota em `backend/src/server.js`:

```javascript
app.post('/api/new-endpoint', async (req, res) => {
  try {
    const { data } = req.body;
    const result = await ollamaService.newMethod(data);
    res.json({ result });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});
```

2. Adicione método no serviço apropriado
3. Adicione método no cliente API do frontend

#### Adicionar Nova Ferramenta

1. Crie botão em `index.html`:
```html
<button class="tool-btn" data-tool="nova-ferramenta">
  <span class="tool-icon">🔧</span>
  <span class="tool-label">Nova Ferramenta</span>
</button>
```

2. Adicione handler em `app.js`:
```javascript
case 'nova-ferramenta':
  showInputModal(
    'nova-ferramenta',
    'Título da Ferramenta',
    'Placeholder...',
    handleNovaFerramenta
  );
  break;
```

3. Implemente a função handler

### Testar Endpoints

Use curl para testar endpoints:

```bash
# Explicar conceito
curl -X POST http://localhost:3003/api/explain \
  -H "Content-Type: application/json" \
  -d '{"concept": "Blockchain"}'

# Gerar subtópicos
curl -X POST http://localhost:3003/api/subtopics \
  -H "Content-Type: application/json" \
  -d '{"topic": "Astronomia"}'
```

### Debug

Ativar logs detalhados:

```javascript
// Backend - adicione ao início de server.js
app.use((req, res, next) => {
  console.log(`${req.method} ${req.path}`, req.body);
  next();
});

// Frontend - api.js já inclui logs
console.log('API Error:', error);
```

## Troubleshooting

### Ollama Não Conecta

**Problema:** `Error: connect ECONNREFUSED 127.0.0.1:11434`

**Solução:**
```bash
# Verificar se Ollama está em execução
ollama serve

# Testar manualmente
curl http://localhost:11434/api/tags
```

### Modelo Não Encontrado

**Problema:** `Error: model 'llama3.2:1b' not found`

**Solução:**
```bash
# Listar modelos instalados
ollama list

# Instalar modelo necessário
ollama pull llama3.2:1b
```

### CORS Error no Frontend

**Problema:** `Access to fetch blocked by CORS policy`

**Solução:**

Verifique `backend/src/config/config.js`:
```javascript
cors: {
  origin: '*', // ou especifique domínios permitidos
  credentials: true
}
```

### Porta em Uso

**Problema:** `Error: listen EADDRINUSE: address already in use :::3003`

**Solução:**
```bash
# Encontrar processo usando a porta
lsof -i :3003

# Terminar processo
kill -9 <PID>

# Ou altere a porta no .env
PORT=3004
```

### Backend Não Responde

**Verificações:**

1. Ollama está a correr?
   ```bash
   ollama serve
   ```

2. Dependências instaladas?
   ```bash
   cd backend
   npm install
   ```

3. Variáveis de ambiente corretas?
   ```bash
   cat .env
   ```

4. Porta correta no frontend?
   ```javascript
   // frontend/js/api.js
   const API_BASE_URL = 'http://localhost:3003';
   ```

### Respostas Lentas da IA

**Otimizações:**

1. Use modelo mais pequeno:
   ```bash
   ollama pull llama3.2:1b
   ```

2. Ajuste timeouts em `api.js`:
   ```javascript
   const timeout = 60000; // aumentar para 60s
   ```

3. Reduza tamanho das respostas:
   ```javascript
   options: {
     temperature: 0.7,
     num_predict: 150  // reduzir tokens
   }
   ```

### Canvas Não Atualiza

**Soluções:**

1. Limpar cache do navegador (Ctrl+Shift+Del)
2. Verificar console do navegador (F12) para erros
3. Recarregar página com cache limpo (Ctrl+F5)

## Modelos de IA Recomendados

### Para Uso Geral

| Modelo | Tamanho | Velocidade | Qualidade | Uso RAM |
|--------|---------|------------|-----------|---------|
| llama3.2:1b | 1.3GB | ⚡⚡⚡ | ⭐⭐⭐ | ~2GB |
| llama2 | 3.8GB | ⚡⚡ | ⭐⭐⭐⭐ | ~4GB |
| mistral | 4.1GB | ⚡⚡ | ⭐⭐⭐⭐ | ~5GB |

### Para Tarefas Específicas

| Modelo | Especialização |
|--------|----------------|
| codellama | Programação e código |
| llama2-uncensored | Respostas sem restrições |
| neural-chat | Conversação natural |
| orca-mini | Raciocínio lógico |

### Instalar Múltiplos Modelos

```bash
# Instalar vários modelos
ollama pull llama3.2:1b
ollama pull mistral
ollama pull codellama

# Listar modelos instalados
ollama list

# Alternar modelo no .env
OLLAMA_MODEL=mistral
```

## Performance

### Benchmarks

Sistema de teste: MacBook Pro M1, 16GB RAM

| Operação | Tempo Médio | Primeiro Uso | Com Cache |
|----------|-------------|--------------|-----------|
| Explicar Conceito | 2-4s | 3-5s | <100ms |
| Gerar Subtópicos | 1-3s | 2-4s | <100ms |
| Criar Quiz | 3-6s | 4-7s | <100ms |
| Gerar Diagrama | 2-5s | 3-6s | <100ms |
| Resumir Texto | 1-3s | 2-4s | <100ms |

### Otimizações

1. **Use modelo adequado**: Modelos menores são mais rápidos
2. **Cache automático**: Respostas frequentes são cacheadas
3. **Ollama pré-aquecido**: Mantenha Ollama em execução
4. **Modelo pré-carregado**: Execute `ollama run modelo` antes

## Atalhos de Teclado

| Atalho | Ação |
|--------|------|
| `Ctrl/Cmd + Enter` | Submeter tópico |
| `Ctrl/Cmd + K` | Focar campo de entrada |
| `Esc` | Fechar modais |
| `Delete` | Remover nós selecionados |
| `Shift + Click` | Seleção múltipla |
| `Mouse Wheel` | Zoom |
| `Click + Drag (canvas vazio)` | Pan |

## Contribuir

Contribuições são bem-vindas! Para contribuir:

### 1. Fork o Projeto

```bash
git clone https://github.com/seu-usuario/learning-canvas.git
cd learning-canvas
git checkout -b feature/nova-funcionalidade
```

### 2. Fazer Alterações

- Siga o estilo de código existente
- Adicione comentários explicativos
- Teste todas as funcionalidades

### 3. Commit e Push

```bash
git add .
git commit -m "Adiciona nova funcionalidade X"
git push origin feature/nova-funcionalidade
```

### 4. Criar Pull Request

1. Vá para o repositório no GitHub
2. Clique em "New Pull Request"
3. Descreva as alterações detalhadamente
4. Aguarde revisão

### Guidelines

- Código limpo e bem documentado
- Commits atómicos e descritivos
- Testes para novas funcionalidades
- Documentação atualizada
- Respeito pela estrutura existente

## Roadmap

### Versão 1.1 (Próxima)
- [ ] Sistema de temas (claro/escuro)
- [ ] Atalhos de teclado personalizáveis
- [ ] Exportar para PDF/PNG
- [ ] Templates de mapas pré-definidos

### Versão 1.2
- [ ] Colaboração em tempo real
- [ ] Partilhar mapas via URL
- [ ] Histórico de versões
- [ ] Pesquisa global

### Versão 2.0
- [ ] Aplicação desktop (Electron)
- [ ] App móvel (React Native)
- [ ] Sincronização na nuvem
- [ ] API pública

## Segurança

### Dados Locais

- **Nenhum dado enviado**: Toda a processamento é local
- **Privacidade total**: Informações sensíveis não saem do computador
- **Sem tracking**: Não recolhemos dados de uso
- **Open source**: Código auditável

### Recomendações

- Mantenha Ollama atualizado
- Use HTTPS em produção
- Configure firewall adequadamente
- Faça backups regulares dos mapas

## Licença

Este projeto está licenciado sob a MIT License - veja o arquivo LICENSE para detalhes.

### MIT License

```
Copyright (c) 2024 Learning Canvas

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Agradecimentos

- **Ollama Team** - Framework de IA local incrível
- **Meta AI** - Modelos Llama
- **Mistral AI** - Modelo Mistral
- **Comunidade Open Source** - Contribuições e feedback

## Suporte

### Encontrou um Bug?

Abra uma issue no GitHub com:
- Descrição detalhada do problema
- Passos para reproduzir
- Logs relevantes
- Sistema operativo e versões

### Dúvidas?

- Consulte este README
- Verifique issues existentes no GitHub
- Abra uma nova issue com a tag "question"

### Contato

- GitHub: GoncaloCoimbra
- Email:  goncalo.pinho.coimbra

---

**Feito com ❤️ por entusiastas da educação e IA local**

⭐ Se este projeto foi útil, considere dar uma estrela no GitHub!