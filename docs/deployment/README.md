# Deployment guides

These instructions describe repository build configuration. They do not authorize a deploy or imply that billing, CORS, provider isolation, or production readiness has been verified.

- [Render API and static sites](render.md)
- [Environment variables](environment-variables.md)
- [Atlas staging setup and recovery](atlas.md)
- [Cloudinary setup and privacy acceptance](cloudinary.md)
- [GitHub publication boundaries](github-publication.md)

## Current service status

The owner has designated these existing Render origins as the temporary public production addresses: API `https://yomart-api.onrender.com`, admin `https://yomart-admin.onrender.com`, and customer storefront `https://yomart.onrender.com`. No custom domain is planned. A local production build using these origins is not evidence that a corresponding Render deployment is current; verify Render deployment commit and build state separately.
