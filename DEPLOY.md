# 📋 Guia de Publicação no GitHub Pages

## Passo 1: Criar Repositório no GitHub

1. Acesse [github.com](https://github.com) e faça login
2. Clique em "New repository" (botão verde)
3. Nome sugerido: `portfolio` ou `gilberto-portfolio`
4. Deixe como **público**
5. **NÃO** marque "Initialize with README" (já temos um)
6. Clique em "Create repository"

## Passo 2: Fazer Upload dos Arquivos

### Opção A: Via Interface Web (Mais Simples)

1. No repositório criado, clique em "uploading an existing file"
2. Arraste todos os arquivos do portfólio:
   - index.html
   - icon.png
   - pasta images/
   - CNAME
   - README.md
   - .gitignore
3. Adicione uma mensagem: "Initial commit - Portfolio"
4. Clique em "Commit changes"

### Opção B: Via Git (Linha de Comando)

Abra o terminal na pasta do projeto e execute:

```bash
git init
git add .
git commit -m "Initial commit - Portfolio"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git
git push -u origin main
```

## Passo 3: Ativar GitHub Pages

1. No repositório, vá em **Settings** (Configurações)
2. No menu lateral, clique em **Pages**
3. Em "Source", selecione:
   - Branch: **main**
   - Folder: **/ (root)**
4. Clique em **Save**
5. Aguarde alguns minutos

Seu site estará disponível em: `https://seu-usuario.github.io/nome-repositorio/`

## Passo 4: Configurar Domínio Customizado (gilberto.com.br)

### 4.1 Registrar o Domínio

1. Acesse [registro.br](https://registro.br)
2. Pesquise "gilberto.com.br"
3. Se disponível, registre o domínio (~R$ 40/ano)
4. Complete o cadastro e pagamento

### 4.2 Configurar DNS no Registro.br

Após registrar o domínio, configure os registros DNS:

1. Acesse o painel do Registro.br
2. Vá em "DNS" > "Editar Zona"
3. Adicione os seguintes registros:

**Para usar www.gilberto.com.br:**
```
Tipo: CNAME
Nome: www
Dados: seu-usuario.github.io.
TTL: 3600
```

**Para usar gilberto.com.br (sem www):**
```
Tipo: A
Nome: @
Dados: 185.199.108.153
TTL: 3600

Tipo: A
Nome: @
Dados: 185.199.109.153
TTL: 3600

Tipo: A
Nome: @
Dados: 185.199.110.153
TTL: 3600

Tipo: A
Nome: @
Dados: 185.199.111.153
TTL: 3600
```

4. Salve as alterações

### 4.3 Configurar no GitHub Pages

1. Volte ao GitHub > Settings > Pages
2. Em "Custom domain", digite: **gilberto.com.br**
3. Clique em **Save**
4. Marque a opção **"Enforce HTTPS"** (aguarde alguns minutos se não estiver disponível)

### 4.4 Aguardar Propagação

- A propagação DNS pode levar de 1 a 48 horas
- Geralmente funciona em poucas horas
- Você pode verificar em: [whatsmydns.net](https://www.whatsmydns.net/)

## ✅ Verificação

Após a propagação, seu portfólio estará acessível em:
- https://gilberto.com.br
- https://www.gilberto.com.br (se configurou CNAME)

## 🔄 Atualizações Futuras

Para atualizar o portfólio:

1. Edite os arquivos localmente
2. Faça commit e push:
```bash
git add .
git commit -m "Atualização do portfólio"
git push
```

3. As mudanças aparecerão em alguns minutos

## 🆘 Problemas Comuns

**Site não carrega após 24h:**
- Verifique se os registros DNS estão corretos
- Confirme que o arquivo CNAME existe no repositório
- Verifique se o GitHub Pages está ativo em Settings > Pages

**Erro de certificado SSL:**
- Aguarde algumas horas após configurar o domínio
- Desmarque e marque novamente "Enforce HTTPS"

**Imagens não aparecem:**
- Verifique se a pasta images/ foi enviada corretamente
- Confirme os caminhos no index.html

## 📞 Suporte

- GitHub Pages: [docs.github.com/pages](https://docs.github.com/pages)
- Registro.br: [registro.br/suporte](https://registro.br/suporte)
