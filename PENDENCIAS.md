# Pendências — Cooperativa Ecoserra

> **Loja desligada (01/10/2026):** a Ecoserra decidiu lançar a loja só no ano que vem. O site
> está no ar **sem loja** (`conteudo/site.json → loja.ativa: false`): não há /loja/ nem /carrinho/,
> nem link, carrinho, seção da home ou preço. O código e o catálogo continuam no repositório.
> Os endereços de produto do site antigo (`/produtos`, `/congelados/*`, `/frutas/*`,
> `/produtos-in-natura/*`) e `/loja/*`, `/carrinho/*` levam para `/sobre/` com redirecionamento
> **temporário (302)**. As pendências da loja abaixo ficam para o lançamento.

### Para religar a loja
1. `conteudo/site.json → loja.ativa: true`.
2. `redirects.json`: apagar as regras `/loja/*` e `/carrinho/*`; voltar `/produtos`,
   `/congelados/*`, `/frutas/*` e `/produtos-in-natura/*` para `/loja/` e tirá-las de
   `"temporarios"` (voltam a ser 301); rodar `node scripts/gerar-redirects.mjs`.
3. Home: renumerar os rótulos (`Banca 02 — EcoIlha` → `Banca 03`, `Banca 03 — Seja cooperado`
   → `Banca 04`), porque a vitrine volta a ser a Banca 02.
4. 404 (`naoEncontrada`): se quiser, voltar o botão "Ir para a loja" (`/loja/`).
5. Rodapé e descrição: voltar a falar da entrega quando as zonas estiverem no painel.
6. Conferir as pendências da loja abaixo (catálogo real, fotos, entrega, pagamento).

## Da cooperativa
- [ ] **Cadastrar os produtos reais no Tombo CMS** (Loja → Produtos): preço, unidade, estoque, foto, marcar "Orgânico" e preencher "Origem" (grupo de base · município). Depois clicar em **"Publicar catálogo no site"**: o catálogo de demonstração (preços de exemplo) é substituído e o aviso "Loja em demonstração" some.
- [ ] **Fotos dos produtos**: as do site antigo não existem mais no servidor (HTTP 404). Hoje só a maçã tem foto (recorte de uma foto do galpão); os outros mostram "Foto em breve".
- [ ] Fotos das famílias (toparam aparecer) para a procedência e a página Sobre.
- [ ] Logo em vetor (SVG/PDF): o menu e o rodapé já usam o logotipo do site antigo (PNG com fundo transparente, 704 px), mas um vetor fica mais nítido. O da Ecoilha tem fundo branco.
- [ ] **Logos dos parceiros em melhor qualidade** (revisão 1): a home e a página Parceiros usam os arquivos do site antigo (979×478, com fundo). Se a cooperativa tiver outros parceiros ou versões novas, trocar em `public/img/logos/` e na seção `logos` do `site.json`.
- [ ] Confirmar o texto da Ecoilha como ficou no site (revisão 1: só pontuação e "Grande Florianópolis" com maiúscula; as siglas PNAE e PAA entraram junto dos nomes dos programas).
- [ ] Zonas e dias de entrega (Serra Catarinense e Florianópolis) no painel: Loja → Entrega.
- [ ] Confirmar o WhatsApp de pedidos (hoje o site mostra os dois telefones como telefone), o Instagram e o CNPJ da matriz (só o da filial Ecoilha aparece, na Transparência).
- [ ] Tamanho e preço da cesta da semana.
- [ ] **Transparência, seção 04 (Prestação de contas)**, incluída em 10/12/2026 a pedido da diretora do projeto (documento "Mudanças no site TRANSPARÊNCIA 2"): atualizar conforme o avanço da parceria. Execução até 02/11/2027; prestação de contas final prevista para 31/01/2028; depois disso, trocar o "Resultado da análise". No mesmo pedido, a seção 03 passou de valores mensais para os valores por ano (2026 e 2027).

## Técnicas
- [ ] Conectar o repositório à Vercel e, no Tombo CMS (site ecoserra → Outros endereços), cadastrar o endereço de prévia da Vercel: sem isso a API da loja e o formulário recusam o site (CORS).
- [ ] Conferir se o identificador do site no Tombo CMS é `ecoserra` (usado em `formEndpoint` e em `conteudo/loja/catalogo.json → site`).
- [ ] Abrir a loja no painel quando os produtos estiverem cadastrados (API responde 503 com a loja fechada; o site continua mostrando o preço do catálogo).
- [ ] Pagamento (Pix pelo Mercado Pago): o botão "Finalizar pedido" está desligado até o checkout existir.
- [ ] Domínio: `site.json → url` já está como www.cooperativaecoserra.com.br; apontar o DNS para a Vercel na entrega.

## Foto da seção "Quem somos" (home)
- [x] 03/11/2026: a foto da banca foi ampliada 2x com IA (Real-ESRGAN realesr-general-x4v3, rodado em numpy na sessão) e ficou nítida; mesmo enquadramento. **Não pedir fotos novas à cooperativa**: o dono prefere o mínimo de contato, então o que der para resolver por conta própria (como esta ampliação) é o caminho. Branches `foto-banca-a` e `fotos-banca` (testes antigos) podem ser apagados.

## Foto da abertura (hero)
- [x] Última foto do hero: foto de grupo dos cooperados enviada pela cooperativa (02/10/2026), no lugar da araucária provisória (Wikimedia, CC BY-SA) — crédito retirado do rodapé.
- [x] 03/11/2026: família na estufa (1400 px), caixas no galpão (2080 px, capa de /sobre/) e sede em Lages (2080 px) também ampliadas com IA. Rostos conferidos (naturais).
