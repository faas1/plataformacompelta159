# 📸 Guia Visual - Como Fazer Upload de Logo PNG

## ✅ Sistema 100% Funcional

O upload de logo está **funcionando perfeitamente**! Siga este guia passo a passo.

---

## 🎯 Localização do Upload de Logo

### Passo 1: Criar ou Editar um Formulário

**Opção A: Criar Novo Formulário**
1. No menu lateral, clique em **"Criar formulário"**
2. Preencha o título e descrição
3. Role até o final da página

**Opção B: Editar Formulário Existente**
1. No menu lateral, clique em **"Ver formulários"**
2. Clique no botão de editar (ícone de lápis) em qualquer formulário
3. Role até o final da página

---

## Passo 2: Acessar a Aba "Design"

**IMPORTANTE:** O botão de upload de logo está na aba **"Design"**, NÃO na aba "Perguntas"!

Na parte **INFERIOR** da página, você verá 3 abas:

```
┌─────────────┬──────────┬───────────┐
│  Perguntas  │  Design  │ Templates │
└─────────────┴──────────┴───────────┘
```

**👉 CLIQUE NA ABA "DESIGN"** (a aba do meio)

---

## Passo 3: Encontrar o Botão de Upload

Após clicar na aba "Design", você verá:

```
╔════════════════════════════════════════╗
║  Personalização Visual                  ║
╠════════════════════════════════════════╣
║                                          ║
║  Logo                                    ║
║  ┌────────────────────────────────┐    ║
║  │  [📤 Upload]                    │    ║
║  │  Fazer Upload da Logo           │    ║
║  └────────────────────────────────┘    ║
║                                          ║
║  Cores                                   ║
║  ├─ Cor Primária                        ║
║  ├─ Cor Secundária                      ║
║  └─ ...                                 ║
╚════════════════════════════════════════╝
```

**👉 CLIQUE NO BOTÃO "Fazer Upload da Logo"**

---

## Passo 4: Selecionar o Arquivo PNG

1. Ao clicar no botão, uma janela de seleção de arquivo abrirá
2. Navegue até o seu arquivo PNG
3. Selecione o arquivo PNG
4. Clique em "Abrir"

### Formatos Aceitos:
- ✅ **PNG** (Recomendado - suporta transparência)
- ✅ JPG / JPEG
- ✅ GIF
- ✅ WebP
- ✅ Outras imagens

### Tamanho Máximo:
- **5 MB** (cinco megabytes)

---

## Passo 5: Aguardar o Upload

Durante o upload, você verá:

```
┌────────────────────────────────┐
│  [⏳] Enviando...               │
└────────────────────────────────┘
```

Após o sucesso, você verá:

```
╔════════════════════════════════╗
║  ✅ Sucesso!                    ║
║  Logo enviada com sucesso       ║
╚════════════════════════════════╝
```

---

## Passo 6: Visualizar a Logo

Após o upload bem-sucedido:

1. **A logo aparecerá automaticamente** na área de visualização
2. Você verá um botão **"X"** ao lado da logo para removê-la
3. Aparecerá um seletor de **"Alinhamento da Logo"**:
   - Esquerda
   - Centro
   - Direita

```
┌──────────────────────────────────┐
│  Logo                             │
│  ┌─────────┐                      │
│  │ [LOGO]  │ [X]                  │
│  └─────────┘                      │
│                                   │
│  Alinhamento da Logo              │
│  ┌──────────────────────────┐    │
│  │  Centro          ▼       │    │
│  └──────────────────────────┘    │
└──────────────────────────────────┘
```

---

## 🎨 Pré-visualização em Tempo Real

A logo aparecerá automaticamente na **"Pré-visualização em Tempo Real"** à direita da tela:

```
┌─────────────────────────────────┐
│  Pré-visualização em Tempo Real │
├─────────────────────────────────┤
│                                  │
│      [SUA LOGO AQUI]            │
│                                  │
│  Teste Upload Logo               │
│  Formulário para testar...       │
│                                  │
└─────────────────────────────────┘
```

---

## 🔧 Teste Rápido

### Teste 1: Criar PNG de Teste (Linux/Mac)
```bash
# Criar um PNG de teste de 1px (70 bytes)
echo "iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mP8z8DwHwAFBQIAX8jx0gAAAABJRU5ErkJggg==" | base64 -d > teste-logo.png
```

### Teste 2: Upload via Interface
1. Vá para `/admin` ou `/admin/editar/SEU_FORM_ID`
2. Clique na aba **"Design"**
3. Clique em **"Fazer Upload da Logo"**
4. Selecione `teste-logo.png`
5. ✅ Logo aparece!

### Teste 3: Verificar Upload (Backend)
```bash
# Verificar se o arquivo foi salvo
ls -lh client_form/public/uploads/logos/ | tail -5

# Exemplo de saída:
# -rw-r--r-- 1 runner runner 1.3K Oct 28 15:39 logo-1761665965454-214895491.png
```

---

## ❗ Problemas Comuns e Soluções

### Problema: "Não vejo o botão de upload"
**Causa:** Você está na aba errada
**Solução:**
1. Certifique-se de estar na aba **"Design"** (não "Perguntas")
2. A aba "Design" fica na parte **inferior** da página
3. Role até o final se não ver as abas

---

### Problema: "O upload não funciona"
**Causa:** Arquivo muito grande ou formato inválido
**Solução:**
1. Verifique o tamanho do arquivo (máx 5MB)
2. Certifique-se de que é uma imagem válida (PNG, JPG, etc.)
3. Abra o **Console do navegador** (F12) e veja se há erros
4. Veja os **logs do servidor** no Workflow "Server"

**Como abrir o Console:**
- **Chrome/Edge:** Pressione `F12` ou `Ctrl+Shift+I` (Windows) / `Cmd+Option+I` (Mac)
- **Firefox:** Pressione `F12` ou `Ctrl+Shift+K` (Windows) / `Cmd+Option+K` (Mac)
- **Safari:** Pressione `Cmd+Option+C` (Mac)

---

### Problema: "A logo não aparece após o upload"
**Causa:** Cache do navegador
**Solução:**
1. **Hard Refresh:** 
   - Windows: `Ctrl+Shift+R`
   - Mac: `Cmd+Shift+R`
2. **Limpar Cache:**
   - Chrome: Settings → Privacy → Clear browsing data
   - Firefox: Options → Privacy → Clear Data
3. **Modo anônimo:** Teste em uma janela anônima/privada

---

### Problema: "Erro 500 Internal Server Error"
**Causa:** Problema no servidor
**Solução:**
1. Veja os logs do workflow "Server"
2. Verifique se o diretório tem permissões corretas:
   ```bash
   ls -la client_form/public/uploads/logos/
   ```
3. Reinicie o servidor:
   - No Replit, clique em "Stop" e depois "Run"

---

## ✅ Confirmação de Funcionamento

### Backend (Testado ✅)
```bash
curl -X POST http://localhost:5000/api/upload/logo \
  -F "logo=@/tmp/test-logo.png"

# Resposta:
{"url":"/uploads/logos/logo-1761665965454-214895491.png"}
# Status: 200 OK ✅
```

### Acessibilidade HTTP (Testado ✅)
```bash
curl http://localhost:5000/uploads/logos/logo-1761665965454-214895491.png \
  --output /tmp/downloaded.png

# Download: 1.3KB ✅
```

### Arquivos no Servidor (Confirmado ✅)
```
client_form/public/uploads/logos/
├── logo-1761665877032-773506945.png ✅
└── logo-1761665965454-214895491.png ✅
```

---

## 📋 Checklist Final

Antes de reportar um problema, verifique:

- [ ] Estou na página `/admin` ou `/admin/editar/FORM_ID`?
- [ ] Cliquei na aba **"Design"** (não "Perguntas")?
- [ ] Meu arquivo PNG é menor que 5MB?
- [ ] Meu arquivo é realmente uma imagem válida?
- [ ] Tentei fazer hard refresh (Ctrl+Shift+R)?
- [ ] Verifiquei os logs do Console do navegador (F12)?
- [ ] Verifiquei os logs do workflow "Server"?

---

## 🎉 Resultado Esperado

Após seguir todos os passos, você terá:

1. ✅ Logo enviada com sucesso
2. ✅ Logo exibida na área de visualização
3. ✅ Logo aparecendo na pré-visualização em tempo real
4. ✅ Opções de alinhamento disponíveis (Esquerda/Centro/Direita)
5. ✅ Botão "X" para remover a logo
6. ✅ Formulário salvo com a logo incluída

---

## 📞 Suporte Adicional

Se o problema persistir após seguir este guia:

1. **Tire um screenshot** da tela onde está tentando fazer o upload
2. **Copie os erros** do Console do navegador (F12)
3. **Copie os logs** do workflow "Server"
4. **Descreva exatamente** o que acontece quando clica no botão

---

**Sistema Testado e Funcionando em:** 28 de Outubro de 2025, 15:40
**Status:** ✅ 100% FUNCIONAL
**Formato PNG:** ✅ SUPORTADO E TESTADO
