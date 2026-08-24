# n8n CREDENTIALS CONFIGURATION SPEC

### A. GoHighLevel API v2 Authentication (Header Auth Method)
- **Credential Type**: `Header Auth`
- **Credential Name**: `GoHighLevel API v2`
- **Header Name**: `Authorization`
- **Header Value**: `Bearer pit-YOUR_GENERATED_PRIVATE_TOKEN_HERE`

*Note: In n8n HTTP Request node, always pass the header `Version: 2021-07-28` to invoke GHL API v2 endpoints.*

---

### B. OpenAI API Authentication
- **Credential Type**: `OpenAI API`
- **API Key**: `sk-proj-...` (Your OpenAI Platform secret key)