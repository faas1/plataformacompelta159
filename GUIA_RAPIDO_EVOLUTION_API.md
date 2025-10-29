# 🚀 Guia Rápido - Como Configurar a Evolution API

## ✅ O Que Já Está Pronto

O sistema já está configurado e funcionando com:

### 📊 Banco de Dados
- ✅ **37 tabelas** criadas e sincronizadas
- ✅ **7 etiquetas WhatsApp** padrão instaladas:
  - 🟢 **Aprovado** - Cliente qualificado
  - ⚪ **Não Aprovado** - Cliente não qualificado  
  - 🔵 **Em Análise** - Aguardando análise
  - 🟠 **Incompleto** - Formulário não terminado
  - 🟡 **Visualizou** - Abriu o link
  - 🟡 **Aguardando** - Link enviado
  - ⚪ **Não fez** - Sem atividade

### 💾 Dados de Demonstração
- ✅ **5 leads de exemplo** criados com diferentes status
- ✅ **Configuração Evolution API** de exemplo no banco
- ✅ **Sistema de sincronização** Supabase ↔ PostgreSQL pronto

## 🔧 Como Configurar a Evolution API

### Passo 1: Acessar as Configurações

1. **Faça login no sistema**
   - URL: http://localhost:5000 (ou URL do seu Replit)
   - Email: `daviemericko@gmail.com`
   - Senha: (veja no arquivo `start.sh`)

2. **Acesse o WhatsApp Dashboard**
   - Clique no ícone **WhatsApp** (💬) no menu superior
   - Ou acesse diretamente: `/whatsapp`

3. **Entre nas Configurações**
   - Clique no botão **Settings** (⚙️) no canto superior direito
   - Ou acesse: `/whatsapp/settings`

### Passo 2: Preencher as Credenciais

Na página de configurações, preencha os 3 campos:

#### 🌐 API URL
```
http://seu-servidor-evolution.com:8080
```
**Exemplo:** `http://103.199.187.145:8080`

**Onde encontrar:**
- URL do seu servidor Evolution API
- Geralmente na porta 8080 ou 443 (HTTPS)

#### 🔑 API Key
```
SUA-CHAVE-API-AQUI
```
**Exemplo:** `10414D921BD3-4EC3-A745-AC2EBB189044`

**Onde encontrar:**
- Gerada ao criar uma instância na Evolution API
- Normalmente está nas configurações da sua instância
- É uma string alfanumérica longa

#### 📱 Instance Name
```
nome-da-sua-instancia
```
**Exemplo:** `nexus intelligence` ou `minha-empresa`

**Onde encontrar:**
- Nome que você deu à instância ao criar
- Geralmente é o nome da sua empresa ou projeto

### Passo 3: Salvar e Testar

1. **Clique em "Salvar"**
   - As credenciais serão armazenadas no banco de dados
   - Aparecerá uma mensagem de sucesso

2. **Clique em "Testar Conexão"**
   - O sistema vai verificar se consegue conectar à Evolution API
   - Você verá o status da conexão:
     - ✅ **WhatsApp Conectado** - Tudo OK, pronto para usar!
     - ⚠️ **WhatsApp Desconectado** - API configurada, mas precisa conectar o WhatsApp
     - ❌ **Erro** - Credenciais incorretas, verifique os dados

### Passo 4: Conectar o WhatsApp (se necessário)

Se o teste mostrar "WhatsApp Desconectado":

1. Acesse o **Evolution API Manager** no navegador
2. Encontre sua instância (`nexus intelligence`)
3. Clique em "Conectar"
4. Escaneie o **QR Code** com seu WhatsApp Business
5. Aguarde a conexão ser estabelecida
6. Volte ao sistema e teste novamente

## 📱 Como Usar o Sistema

### Ver Conversas e Leads

1. Acesse `/whatsapp` (dashboard principal)
2. Você verá a lista de conversas/leads
3. Cada lead tem uma **etiqueta colorida** mostrando o status:
   - Status do formulário (enviado, visualizado, completo, etc.)
   - Status de qualificação (aprovado, reprovado, em análise)

### Enviar Mensagens

1. Clique em uma conversa
2. Digite sua mensagem no campo inferior
3. Pressione Enter ou clique em Enviar
4. Suporta:
   - ✅ Texto
   - ✅ Áudio (gravação via microfone)
   - ✅ Imagens
   - ✅ Vídeos
   - ✅ Documentos

### Ver Etiquetas em Tempo Real

O sistema sincroniza automaticamente:
- **A cada 10 segundos** busca novos dados do Supabase
- **Atualiza as etiquetas** baseado no status do formulário
- **Mostra o estágio** do cliente em tempo real

## 🔄 Sincronização Supabase (Opcional)

Para integrar com formulários do Supabase:

### Opção 1: Via Secrets do Replit (Recomendado)

1. Vá em **Tools → Secrets** no Replit
2. Adicione:
   ```
   SUPABASE_URL=https://seu-projeto.supabase.co
   SUPABASE_ANON_KEY=sua-chave-anon
   ```
3. Reinicie o servidor

### Opção 2: Via Banco de Dados

```sql
UPDATE app_settings 
SET 
  supabase_url = 'https://seu-projeto.supabase.co',
  supabase_anon_key = 'sua-chave-anon',
  updated_at = NOW()
WHERE id = 1;
```

### Opção 3: Via API Manual

```bash
curl -X POST http://localhost:5000/api/leads/sync-from-supabase
```

## 🎯 Fluxo Completo de Uso

### 1. Cliente Recebe Link do Formulário
- Enviado via WhatsApp
- Link único com tracking

### 2. Cliente Preenche o Formulário
- Dados salvos no Supabase
- Sistema calcula pontuação
- Define status de qualificação

### 3. Sincronização Automática
- Dados copiados para PostgreSQL local
- Etiqueta atribuída automaticamente
- WhatsApp Dashboard atualizado

### 4. Visualização no Dashboard
- Lead aparece com etiqueta colorida
- Status visível em tempo real
- Histórico completo de atividades

### 5. Gestão pelo Operador
- Ver todas as conversas
- Filtrar por status
- Enviar mensagens
- Atualizar qualificação

## 📚 Documentação Adicional

- **Setup Completo**: `SETUP_INICIAL.md`
- **Guia Evolution API**: `GUIA_EVOLUTION_API_MIDIA.md`
- **Sistema de Etiquetas**: `SISTEMA_ETIQUETAS_WHATSAPP.md`
- **Troubleshooting**: `DIAGNOSTICO_ERRO_EVOLUTION_API.md`
- **README Geral**: `README.md`

## 🆘 Problemas Comuns

### Evolution API não conecta
- ✅ Verifique se a URL está correta (com http:// ou https://)
- ✅ Confirme que a API Key está correta
- ✅ Teste se o servidor está acessível: `curl http://sua-api:8080`

### WhatsApp desconectado
- ✅ Acesse o Evolution API Manager
- ✅ Reconecte escaneando o QR Code novamente
- ✅ Aguarde alguns segundos após conectar

### Etiquetas não aparecem
- ✅ Verifique se o Supabase está configurado
- ✅ Execute sincronização manual
- ✅ Aguarde 10 segundos (polling automático)
- ✅ Verifique os logs do servidor

### Mensagens não enviam
- ✅ Confirme que o WhatsApp está conectado (teste de conexão)
- ✅ Verifique se o número está no formato correto
- ✅ Veja os logs do servidor para erros

## ✨ Funcionalidades Extras

- **QR Code Display**: Visualize o QR Code diretamente no sistema
- **Histórico Completo**: Todas as atividades do lead são registradas
- **Filtros Avançados**: Filtre por status, data, qualificação
- **Modo Demonstração**: Funciona sem Evolution API para testes
- **Sincronização Automática**: Não precisa fazer nada manualmente

## 🎉 Pronto!

Agora seu sistema está totalmente configurado e pronto para:
- ✅ Gerenciar conversas WhatsApp
- ✅ Qualificar leads automaticamente
- ✅ Visualizar etiquetas em tempo real
- ✅ Enviar e receber mídias
- ✅ Sincronizar com formulários

**Próximos passos:**
1. Configure suas credenciais Evolution API
2. (Opcional) Configure o Supabase para formulários
3. Comece a usar o sistema!

---

**Dúvidas?** Consulte a documentação completa nos arquivos `.md` do projeto.