# Fluxograma: Infraestrutura e Clonagem

Passo a passo técnico para configuração na Hostinger e clonagem de páginas.

```mermaid
flowchart LR
    A[Hostinger] -->|Instalar| B(WordPress)
    B -->|Plugin| C(Elementor)
    C --> D{Possui Arquivo?}
    D -- Sim --> E[Importar JSON/HTML]
    D -- Não --> F[Copiar outerHTML]
    E & F --> G[Edição Obrigatória]
    G --> H[Link de Afiliado nos Botões]
    G --> I[Seu WhatsApp]
    G --> J[Validar SSL/HTTPS]
```