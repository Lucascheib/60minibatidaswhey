# Resumo do repositório: Proteína Sem Fome · 60 Mini Batidos

Página de vendas estática (HTML/CSS/JS puro, sem build), mercado Portugal (PT-PT), hospedada na Vercel.

## Arquivos
- index.html (49 KB): página de vendas completa, 12 blocos, shell mobile de 430px
- politica-privacidade.html: política de privacidade
- vercel.json: cache de 7 dias para /hero, /receitas, /bonus-img e expert-hero.jpg
- hero/: imagens da expert e do mockup (avif + webp, 480/800/1200)
- receitas/: 12 amostras de receitas (webp) usadas no carrossel
- bonus-img/: capas e páginas dos 3 bónus (webp)
- mockup-hero.jpg, expert-hero.jpg: originais
- .gitignore: ignora .claude/ e criativos/ (roteiros internos, não publicados)

## Oferta
- Produto: manual com 60 receitas de mini batidos proteicos para quem usa caneta emagrecedora (Mounjaro/Ozempic/Wegovy)
- Mecanismo: "Método 3 Copos" (3 batidos de 20–25 g = 60–75 g de proteína/dia)
- Pacote Completo: 12,90 € (60 batidos + 3 bónus, valor declarado 35,60 €)
- Básico: 7,90 € (só os batidos)
- Bónus: 1) Tabela "A Minha Meta em 3 Copos" (9,90 €); 2) Preparação da Semana em 20 Min (9,90 €); 3) Os 12 Erros que Tornam o Batido Pesado (7,90 €)
- Garantia 14 dias; checkout na Hotmart (2 links, completo e básico)

## Estrutura da página
Topbar de lançamento, herói (headline + preço + selos), dores, Método 3 Copos (4 passos), categorias por situação (6), carrossel de receitas, o que muda no dia, 3 bónus, preços (2 planos), resumo, garantia, FAQ (8), CTA final, rodapé com avisos legais.

## Tracking
- Meta Pixel 1728015872375859: PageView + InitiateCheckout (EUR) nos botões de compra
- UTMify (utmify-prevent-subids); UTMs repassados ao checkout da Hotmart

## Histórico (git)
1. Página de vendas inicial
2. Pixel instalado (PR #1)
3. Otimização de velocidade (LCP, CLS, peso)
4. Correção de CLS do herói e PageView mais rápido
5. Rastreio de UTMs da UTMify
6. Nova headline, imagem da expert, 12 blocos e política de privacidade (último commit)

## Pendências possíveis
- Links "Termos e Condições", "Contacto" e "Livro de Reclamações" no rodapé: verificar se existem
- Pasta criativos/ não está no repositório (só local do usuário)
