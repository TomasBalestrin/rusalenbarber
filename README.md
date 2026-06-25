# Rusalen Barber — Site (v1)

Landing page de barbearia por assinatura. Estilo **luxo dark + dourado**, inspirado na referência do Pinterest e na identidade da logo Rusalen.

## Como visualizar
Abra o `index.html` no navegador (duplo clique) ou rode um servidor local:

```bash
cd rusalen
python3 -m http.server 8080
# acesse http://localhost:8080
```

## Stack
- HTML + Tailwind (via CDN) — zero build, fácil de iterar.
- Fontes: **Bodoni Moda** (títulos) + **Jost** (texto/UI).
- Paleta: tinta `#0a0807` · dourado `#c9a14e` · champanhe `#e9d6b8` · bronze `#9c6b3f`.

## O que já está pronto
- Navbar fixa (vira sólida ao rolar) + menu mobile.
- Hero, faixa marquee, seção "O Clube", **Planos com toggle Cabelo / Cabelo+Barba**, Serviços extras, Como funciona, CTA final e footer.
- Reveal ao rolar, respeito a `prefers-reduced-motion`, responsivo (375/768/1024/1440).

## ⚠️ Para você completar (quando enviar os arquivos)

### 1. Logo
Hoje há um **monograma temporário em SVG** na navbar. Substitua pela logo oficial:
- Salve em `assets/logo.png` (fundo transparente).
- Na navbar (`index.html`), troque o bloco `<svg ...>` do logo por `<img src="assets/logo.png" alt="Rusalen Barber" class="h-full w-full object-contain" />`.

### 2. Fotos
Os blocos com a classe `photo-slot` são **placeholders**. Para usar uma foto real, adicione no `<div class="photo-slot ...">` o atributo:
```html
style="background-image:url('assets/hero.jpg')"
```
Imagens sugeridas (coloque em `assets/`):
- `hero.jpg` — interior da barbearia (fundo do topo)
- `clube.jpg` — atendimento (seção O Clube, formato vertical 4:5)
- `og-cover.jpg` — imagem de compartilhamento (1200×630)
- `favicon.png`

### 3. Contatos
Em `index.html`, substitua os placeholders:
- WhatsApp: `5519000000000` → número real.
- Telefone: `tel:+5519000000000`.
- Links de Instagram / localização no footer.

## Conteúdo dos planos (já aplicado)
| Plano | Cabelo | Cabelo + Barba |
|-------|--------|----------------|
| Ilimitado | R$ 119,90/mês | R$ 199,90/mês |
| VIP Black | R$ 219,90/mês | R$ 319,90/mês |

Valores "a partir de". Para alterar, edite os atributos `data-cabelo` / `data-barba` nos elementos `.price`.
