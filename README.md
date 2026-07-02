# TowTruck.Download — Site de download do app Vollta

Projeto **irmão** de `TowTruck.Mobile`, `TowTruckBack-end` e `TowTruck.Admin`.
Landing page **estática** (HTML/CSS puro, sem build) para as pessoas **baixarem o APK** do app Vollta.

## Estrutura
```
TowTruck.Download/
├── index.html          # landing page
├── styles.css          # estilos (paleta azul Vollta)
├── assets/favicon.svg
└── downloads/
    └── vollta.apk      # APK público (gerado do TowTruck.Mobile em Release)
```

## Como o app baixado acessa o servidor
O APK em `downloads/vollta.apk` é buildado em **Release**, e nesse modo o app aponta para o
**backend via ngrok** (constante `PublicApiBaseUrl` em `TowTruck.Mobile/Services/Configuration/AppConfig.cs`).
Para o app funcionar para quem baixou, o **túnel ngrok precisa estar ativo** apontando para a API local:

```powershell
ngrok http 8899
```

> Dica: use um **domínio estático grátis** do ngrok (painel → Domains) para a URL não mudar:
> `ngrok http --url=SEU-DOMINIO.ngrok-free.app 8899`.
> Sempre que a URL mudar, atualize `PublicApiBaseUrl` e gere um APK novo.

## Publicar na web
É um site estático — hospede em qualquer lugar:
- **Netlify / Vercel / Cloudflare Pages:** arraste a pasta `TowTruck.Download` (deploy por drag-and-drop) ou conecte o repositório.
- **GitHub Pages:** suba a pasta e ative o Pages.
- **Servidor próprio:** sirva a pasta como estática (Nginx/Apache).

Garanta que o servidor entregue `.apk` com o tipo correto:
`application/vnd.android.package-archive`.

## Atualizar o APK
1. Gere o APK de release do app (ver `TowTruck.Mobile`).
2. Copie/renomeie para `downloads/vollta.apk`.
3. Republique o site.
