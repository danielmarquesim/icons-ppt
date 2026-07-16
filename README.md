# Ícones — Phosphor · Tabler (extensão para PowerPoint)

Uma **busca única e unificada** sobre **Phosphor + Tabler** (sem aba para escolher biblioteca), com **estilo**, **cor** e **tamanho** ajustáveis, inserindo direto no slide **como vetor** (editável no PowerPoint). Tudo MIT, sem atribuição.

Arquivos:
- `taskpane.html` — o painel (roda dentro do PowerPoint).
- `manifest.xml` — registra a extensão e o botão na faixa.
- `assets/icon-*.png` — ícones do botão.

---

## 1. Publicar os arquivos (HTTPS obrigatório)

Uma extensão do Office precisa que o `taskpane.html` esteja num endereço **HTTPS**. O caminho mais simples e gratuito é o **GitHub Pages**.

1. Crie um repositório público, ex.: `ppt-icones`.
2. Suba estes arquivos mantendo a pasta `assets/`:
   ```
   taskpane.html
   manifest.xml
   assets/icon-16.png
   assets/icon-32.png
   assets/icon-80.png
   ```
3. No GitHub: **Settings → Pages → Source: Deploy from a branch → main / (root) → Save**.
4. Em ~1 min sai a URL, ex.: `https://SEU-USUARIO.github.io/ppt-icones/`. Confirme abrindo `.../taskpane.html` no navegador (vai aparecer a interface).

### Ajustar o manifesto
Abra `manifest.xml` e **substitua todas as ocorrências** de
```
https://SEU-USUARIO.github.io/ppt-icones
```
pela sua URL real (mesmo domínio/pasta do Pages). São 6 linhas.

> Alternativa sem GitHub (uso local): rode `npx http-server -S -C cert.pem -K key.pem -p 3000` na pasta (gere o certificado com `npx office-addin-dev-certs install`) e use `https://localhost:3000/...` no manifesto. Desvantagem: o servidor precisa estar rodando toda vez.

---

## 2. Instalar (sideload)

### PowerPoint na Web (mais rápido para testar)
1. Abra uma apresentação em `powerpoint.office.com`.
2. **Início → Suplementos → Mais Suplementos** (ou **Inserir → Suplementos**).
3. Aba **Meus Suplementos → Carregar Meu Suplemento** → selecione `manifest.xml`.

### PowerPoint desktop (Mac)
1. Copie `manifest.xml` para:
   ```
   ~/Library/Containers/com.microsoft.Powerpoint/Data/Documents/wef/
   ```
   (crie a pasta `wef` se não existir).
2. Reinicie o PowerPoint.
3. **Início → Suplementos** → o botão **Ícones / Buscar ícones** aparece na faixa.

### PowerPoint desktop (Windows)
Aponte um compartilhamento de rede para a pasta com o `manifest.xml` em **Arquivo → Opções → Central de Confiabilidade → Configurações → Catálogos de Suplementos Confiáveis**, marque *Mostrar no menu*, reinicie e escolha o catálogo em **Inserir → Meus Suplementos → Pasta Compartilhada**.

---

## 3. Usar

1. Clique em **Buscar ícones** na faixa → o painel abre à direita.
2. Digite a busca. **É uma busca única sobre Phosphor + Tabler juntos** (6.600+ ícones) — não há aba para escolher biblioteca. Aceita inglês e ~168 termos em PT (`escudo`, `nuvem`, `aliança`, `cadeia de valor`, `ameaça`, `conformidade`, `LATAM`…), com acento e plural.
3. Ajuste **Estilo** (Contorno, Preenchido, Negrito, Fino, Leve, Duotone), **cor** (paleta ou seletor) e **tamanho** (em pt). O estilo é unificado: o Phosphor honra todos os pesos; o Tabler, que só tem contorno/preenchido, cai para contorno nos pesos que não possui.
4. Cada ícone mostra um selo discreto no canto — **P** (Phosphor) ou **T** (Tabler). Útil para manter consistência visual no deck (misturar as duas famílias no mesmo slide costuma destoar; o padrão do seu design system é Phosphor primeiro, e no empate ele aparece antes).
5. **Clique num ícone** → ele entra no slide já colorido.
   - Passe o mouse e clique no **⧉** para **copiar o SVG** (útil no seu fluxo com `pptxgenjs`).

O ícone entra como **vetor** (`XmlSvg`). Se a sua versão do PowerPoint não aceitar, o painel cai automaticamente para **PNG em alta resolução** — nesse caso você perde a edição vetorial, mas a cor já vai aplicada.

---

## 4. Personalizar

Tudo no topo do `<script>` em `taskpane.html`:

- **Cores da sua marca** — edite o array `PALETTE` com os HEX da Avanti / Live Ad.
- **Sinônimos PT→EN** — já vem com ~168 termos de negócios, canal e cibersegurança (ex.: *aliança, cadeia de valor, funil, conformidade, ameaça, phishing, LATAM*). Para estender, adicione uma linha no objeto `SYN` mapeando o termo em PT (sem acento) para nomes de ícones em inglês, ex.: `"onboarding":"user-plus checklist rocket"`.
- **Versões dos conjuntos** — em `CFG` (`tablerVer`, `phosphorVer`). Para atualizar, troque o número e pronto.

---

## 5. Problemas comuns

- **Botão não aparece (Mac):** confirme a pasta `wef` e reinicie o PowerPoint. Teste antes na Web, que é mais tolerante.
- **Mudei o manifesto/HTML e o Mac não atualiza:** o PowerPoint no Mac cacheia o suplemento de forma agressiva. Feche o app e rode `rm -rf ~/Library/Containers/com.microsoft.Powerpoint/Data/Library/Caches/*`, depois reabra. (Se você só mudou o `taskpane.html` no GitHub Pages, às vezes basta reabrir o painel — o Pages pode levar ~1 min para propagar.)
- **Falha ao carregar catálogos:** o painel tem uma lista mínima embutida de fallback e continua funcional; verifique a conexão / se o `cdn.jsdelivr.net` está acessível.
- **"Abra dentro do PowerPoint para inserir":** o `taskpane.html` aberto solto no navegador mostra a interface mas não insere — a inserção só existe dentro do host Office.
- **SVG entrou distorcido:** raro, acontece com SVGs complexos; ícones simples do Phosphor/Tabler não costumam ter isso. Se ocorrer, use o **⧉ copiar** e cole, ou reduza o tamanho.
