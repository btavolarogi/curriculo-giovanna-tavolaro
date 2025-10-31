# 📄 Currículo Profissional - Giovanna Tavolaro

Este é um projeto de site estático simples que hospeda meu currículo profissional. O objetivo principal deste projeto é demonstrar proficiência em hospedagem na nuvem utilizando serviços da Amazon Web Services (AWS) para criar uma solução escalável, segura e com baixo custo.

## 🚀 Tecnologias e Arquitetura

O projeto é hospedado inteiramente na nuvem AWS, utilizando uma arquitetura *serverless* para o front-end.

### AWS Services Utilizados:

* **Amazon S3 (Simple Storage Service):** Utilizado para armazenar os arquivos estáticos (`index.html`, `error.html`, `fundo.jpg`). O bucket está configurado com a funcionalidade de Hospedagem de Site Estático.
* **Amazon CloudFront (CDN):** Utilizado como Content Delivery Network (CDN) para distribuir o conteúdo globalmente e adicionar segurança.
    * **HTTPS:** Garante a segurança da comunicação (SSL/TLS) e força o redirecionamento de HTTP para HTTPS.
    * **Performance:** Melhora a velocidade de carregamento ao servir o conteúdo a partir de servidores de borda geograficamente próximos ao usuário.
* **Política de Bucket S3:** Configurada para conceder permissão de leitura pública a todos os objetos (`s3:GetObject`), permitindo que o CloudFront e os usuários finais acessem os arquivos.

## 🔗 Acesso ao Site

O currículo pode ser acessado publicamente através do endpoint seguro do CloudFront.

| Descrição | Link |
| :--- | :--- |
| **Link Público (HTTPS)** | `https://d281iy9ik3sd8q.cloudfront.net`|
| **Endpoint S3 (Origem)** | `http://curriculo-giovanna-tavolaro.s3-website-sa-east-1.amazonaws.com` |

## ⚙️ Notas de Configuração Importantes

* **Protocolo de Origem:** Embora o acesso final seja HTTPS, a conexão entre o CloudFront e o S3 (Origin) foi configurada para **HTTP Only**, pois o S3 Website Endpoint não aceita o protocolo HTTPS por padrão, o que causava o erro `504 Gateway Timeout`.
* **Objeto Raiz:** O **Default Root Object** do CloudFront está configurado como `index.html` para garantir que a página inicial seja carregada corretamente ao acessar a URL raiz.

---

© 2025 Giovanna Tavolaro
