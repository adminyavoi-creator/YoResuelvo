# Contexto de continuidad de YoResuelvo

La rama main identificada contiene versión 0.3.12 código 14. La fuente 0.3.30 código 32 y los cambios desplegados no están integrados en main. Comparar fuentes y despliegues antes de actualizar.

## Estado de publicación

La última versión observada en Play Console era 0.3.29 código 31, enviada a revisión para producción en México con publicación administrada. Verificar estado actual. El AAB 0.3.30 no se generó: Gradle no pudo abrir sockets en el entorno restringido. Compilar, comprobar firma y probar en Android antes de subir.

## Video

Las fuentes 0.3.30 integran el video de inicio original, con sonido y sin controles. Verificar reproducción real en dispositivo y que la aplicación abra al terminar. Fuentes: https://chatgpt.com/library?file_id=libfile_1dd817681a5c8191916d7964bb5db141&account_id=personal

## Mercado Pago

La integración preparada usa Checkout Pro Preferences, OAuth PKCE, tokens cifrados y webhook firmado. La última función documentada es yoresuelvo-payments v16: verificar versión y estado efectivo. El webhook simulado respondió 200, pero OAuth del vendedor de prueba y una compra integral siguen pendientes. Los cobros reales estaban desactivados. No activarlos sin comprobar la configuración actual y completar las pruebas.

Siguientes pasos: vincular vendedor ficticio distinto de la plataforma con especialista aprobado; validar tarifas, cotización, pedido, pago, conciliación, firma, duplicados, reembolso y permisos por perfil. Confirmar comisiones y neto real antes de producción. No repetir migraciones históricas sin inspeccionar la base.

El parche actualizado de backend y PWA está en https://chatgpt.com/library?file_id=libfile_9ceb0e8b300c8191b19ac622caf30666&account_id=personal y el informe completo en https://chatgpt.com/library?file_id=libfile_9dffe4997f0c819189067d370275dd05&account_id=personal. Los enlaces requieren acceso a la cuenta propietaria.

## Integración de fuentes

Comparar primero archivos de la copia 0.3.30 y el parche contra main y despliegues posteriores. Aplicar en rama, verificar pruebas y compilación, y revisar mediante PR. Nunca subir .env, tokens, contraseñas, keystores, caches ni node_modules.

## Pruebas previas

Se documentaron 98 pruebas automatizadas correctas en la copia preparada; no equivalen a una compra real ni garantizan que la versión actual esté validada. La PWA recibió correcciones de caché y CSP; verificar que las fuentes coincidan con lo publicado.
