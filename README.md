# Natan Motos

Site institucional da **Natan Motos**, oficina de motos em Fortaleza-CE. Apresenta os serviços, a galeria de trabalhos, depoimentos e os canais de contato, com foco em levar o cliente ao agendamento pelo WhatsApp.

## Destaques

- Página única responsiva (HTML, CSS e JavaScript puros, sem framework), com seções de serviços, sobre, galeria, depoimentos e contato
- Botão de WhatsApp fixo e links de agendamento com mensagem pré-preenchida
- Mapa do Google Maps e integração com Instagram
- SEO básico: `description`, palavras-chave e Open Graph
- **LGPD:** banner de consentimento de cookies que carrega o Google Analytics só após o aceite, e página de política de privacidade (`privacy.html`)
- Cabeçalhos de segurança no deploy (`_headers`): CSP, HSTS, `X-Frame-Options`, `Referrer-Policy` e `Permissions-Policy`

## Estrutura

```
index.html          página principal
privacy.html        política de privacidade
css/style.css       estilos
js/script.js        interações (menu, rolagem, contadores, galeria com lightbox)
js/cookies-consent.js  consentimento de cookies (LGPD)
images/             logo e fotos
_headers            cabeçalhos HTTP de segurança (Cloudflare Pages)
```

## Rodando localmente

Não há etapa de build. Abra `index.html` no navegador ou sirva a pasta:

```bash
python -m http.server 8000
```

## Contexto

Projeto desenvolvido para um cliente real. Mais trabalhos em [julio-portifolio.pages.dev](https://julio-portifolio.pages.dev/).
