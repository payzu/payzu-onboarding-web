# Changelog

## 0.4.0

### Correções

- O evento que chega com formato inesperado é ignorado, e só links `https`, `http`, `mailto`, `tel` e `sms` são entregues ou abertos.

## 0.3.1

### Correções

- Se a página do `iframe` não responde em 30 s, o SDK entrega `error` com `code: 'page_load_timeout'`. Antes, com o serviço fora do ar, a sua página não recebia aviso nenhum.

## 0.3.0

### Novo

- `mountFaceVerification` e o componente `FaceVerificationFrame` (`@payzu/onboarding-web/react`).
- Domínio próprio: `settings.domain`, `settings.updateDomain` e `settings.deleteDomain` (com o nome de cada linguagem) pedem, leem e removem o domínio em que os links saem. Os SDKs de página e de app abrem o link em qualquer domínio, sem opção nova.

### Mudanças incompatíveis

- As mensagens de link recusado falam em "link", e não mais em `embedUrl`, porque valem também para a `capture_url`.
