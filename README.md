Woz Systems — Documentación completa
Woz Paraguay Holding LLC
1111 Wall Street, New York, NY · Estados Unidos
Documentación integral del sistema dividida en dos partes: la Guía pública completa sobre qué es la plataforma, para quién está pensada, cómo funciona, cómo un usuario extranjero selecciona su país, qué normas de recursos humanos y leyes contempla, cómo instalarla, dónde estará la base de datos y los planes demostrativos; y la Documentación técnica completa sobre lenguajes de programación, librerías, interacción entre lógica, información e interfaz, motores internos de cálculo, variables del sistema y estructura de base de datos preparada.
Parte I · Guía pública completa
Qué es Woz Systems
Woz Systems es una plataforma web empresarial diseñada para centralizar en un mismo entorno la operación comercial, inmobiliaria, contable, financiera, laboral y arquitectónica de una organización. Reúne CRM de clientes, gestión de propiedades y loteamientos con mapas interactivos, seguimiento de vendedores y comisiones, contabilidad con libros y balances, cálculos de recursos humanos, estudio de diseño 2D y 3D, y herramientas de personalización visual de marca y CSS.
El proyecto se encuentra actualmente en etapa de aplicación web interactiva del lado del cliente con arquitectura preparada para producción. Toda la lógica de cálculo, visualización, navegación y personalización funciona hoy en tiempo real desde el navegador sobre datos estructurados en memoria, mientras la estructura relacional de base de datos ya está definida para su conexión remota en PostgreSQL / Supabase.
Para quién está diseñado
￼ Agentes independientes y franquicias inmobiliarias: asesores que necesitan controlar propiedades, prospectos, visitas, cierres, reservas y comisiones desde una sola vista ordenada.
￼ Pequeñas y medianas empresas con personal: organizaciones que buscan coordinar ventas, nómina, contratos laborales, liquidaciones, libros contables, impuestos y flujo de caja en tiempo real.
￼ Estudios de arquitectura y proyectistas: profesionales y estudiantes que trabajan con plantas geométricas 2D, visualización 3D interactiva, cámaras y cómputos matemáticos de obra.
￼ Consultoras de recursos humanos y administración: equipos que elaboran borradores de contratos, calculan remuneraciones, reposos y liquidaciones por despido y mantienen el control operativo de sucursales.
Cómo funciona el sistema en la práctica
1. Captación y seguimiento comercial: en Clientes y CRM se registran contactos, prospectos calificados y conversaciones por canal. Cada lead puede vincularse a un asesor específico para medir su tiempo de respuesta y etapa en el embudo.
2. Gestión de propiedades y loteamientos: en Propiedades se administran casas, departamentos, locales y lotes con código, ubicación, precio, disponibilidad y visualización geográfica mediante Leaflet. El estudio 2D y 3D permite inspeccionar proyectos arquitectónicos vinculados.
3. Ventas, comisiones y perfil de vendedor: cada operación comercial calcula la comisión correspondiente según la tasa editable del asesor. Al seleccionar un vendedor se abre un panel lateral fino y fijo a la derecha sin tapar el fondo, con su foto real, reseña operativa, meta mensual, curva de cierres, mezcla de productos y estado de leads, mientras en el área principal se navega por Resumen, Ventas, Contratos y Análisis.
4. Contabilidad, impuestos y tesorería: los registros alimentan el libro mayor, libro diario, balance general, estado de resultados, cuentas por cobrar y pagar, conciliación bancaria, libros IVA de compras y ventas y flujo de caja proyectado.
5. Recursos humanos y cumplimiento laboral: el área de personal centraliza nóminas, contratos, cálculos de remuneración completa, reposos, liquidaciones y guías de referencia administrativa.
6. Identidad visual y CSS: desde Rebranding de marca cada empresa puede personalizar su nombre, sitio web, logotipo, tipografía, paleta de colores y bordes de forma manual o editando reglas en ⁠custom.css⁠.
Cómo un usuario extranjero puede elegir y usar su país
Cualquier usuario ubicado fuera de Paraguay puede adaptar toda la experiencia a su jurisdicción en pocos pasos desde la barra superior derecha:
1. Abrir el selector de país ubicado en la cabecera superior derecha del sistema.
2. Elegir cualquiera de los 18 países disponibles entre Sudamérica, América del Norte y Europa.
3. El sistema actualiza automáticamente la moneda y su símbolo, los decimales y separadores regionales mediante ⁠Intl.NumberFormat⁠, el tipo de cambio de referencia, el idioma base de la interfaz entre español, inglés o portugués, el organismo tributario, la etiqueta de identificación fiscal, el nombre y tasa del impuesto al valor agregado y la referencia de impuesto corporativo.
4. La selección queda guardada en el navegador dentro de la clave ⁠woz_country⁠ de ⁠localStorage⁠ para mantenerse activa en las siguientes visitas.
País
Región
Moneda
Organismo fiscal
Paraguay
Sudamérica
PYG
DNIT
Argentina
Sudamérica
ARS
ARCA
Brasil
Sudamérica
BRL
RFB
Uruguay
Sudamérica
UYU
DGI
Chile
Sudamérica
CLP
SII
Colombia
Sudamérica
COP
DIAN
Perú
Sudamérica
PEN
SUNAT
Ecuador
Sudamérica
USD
SRI
Bolivia
Sudamérica
BOB
SIN
Estados Unidos
América del Norte
USD
IRS
Canadá
América del Norte
CAD
CRA
México
América del Norte
MXN
SAT
España
Europa
EUR
AEAT
Reino Unido
Europa
GBP
HMRC
Portugal
Europa
EUR
AT
Alemania
Europa
EUR
ELSTER
Francia
Europa
EUR
DGFiP
Italia
Europa
EUR
AdE

Normas de recursos humanos y legislación laboral
El módulo de Recursos Humanos incluye referencias operativas diseñadas para facilitar el cálculo y la documentación laboral, tomando como base principal el régimen laboral paraguayo y parámetros configurables para otros países:
￼ Contratos laborales: generador de borradores con tipo de contrato indefinido o a plazo, datos del trabajador, cargo, salario acordado, fecha de inicio, jornada semanal de referencia y lugar de trabajo.
￼ Remuneraciones y aportes: cálculo de salario base, deducciones, horas extras, recargos y descuentos de seguridad social con constantes definidas en ⁠CONSTANTS_2026⁠.
￼ Reposos y licencias: simulador de días cubiertos por subsidio y días a cargo del empleador.
￼ Liquidación por despido o salida: estimación de preaviso, indemnización, aguinaldo proporcional y vacaciones no gozadas.
￼ Guía administrativa de alta y cumplimiento: pasos referenciales para alta en seguridad social como IPS en Paraguay, control de legajos y asignación de roles internos.
Los cálculos laborales y tributarios cumplen una función de soporte y estimación administrativa. Toda liquidación oficial, contrato definitivo o presentación fiscal debe revisarse y validarse con el contador o asesor legal habilitado en la jurisdicción correspondiente.
Dónde estará la base de datos y cómo se gestiona la información
En la etapa actual, los registros de trabajo se administran en estructuras JavaScript en memoria mientras las preferencias de marca, país, modo oscuro y paneles se guardan en el almacenamiento local del navegador mediante ⁠localStorage⁠. Esto permite operar y probar el sistema de manera inmediata sin instalar servidores.
La estructura relacional completa ya quedó preparada para desplegarse sobre PostgreSQL / Supabase en entorno productivo. Cada registro incorporará una clave de empresa ⁠tenant_id⁠ y políticas de seguridad por fila para garantizar aislamiento total entre organizaciones, sucursales y usuarios.
Cómo instalar y ejecutar la plataforma
1. Descarga o clonado: obtener el repositorio del proyecto desde GitHub y conservar su estructura de carpetas.
2. Ejecución local: abrir la aplicación en cualquier navegador moderno como Chrome, Edge, Safari o Firefox.
3. Publicación en GitHub Pages: dentro del repositorio, ingresar a Settings, luego Pages, seleccionar la rama ⁠main⁠ con la carpeta raíz y guardar para generar la dirección pública.
4. Requisitos de entorno: navegador actualizado y conexión a internet para cargar las librerías externas de estilos, gráficos, mapas, renderizado 3D, iconografía y tipografías.
Precios
Precios sujetos a criterios de cada cliente.
Parte II · Documentación técnica completa
Lenguajes de programación y librerías utilizadas
La aplicación está construida con tecnologías web nativas del lado del cliente sin frameworks compilados. La carga de librerías externas se realiza mediante CDN para mantener portabilidad inmediata:
Tecnología
Versión
Responsabilidad en el sistema
HTML5
Estándar web
Estructura semántica del sidebar principal, cabecera superior, contenedor de vistas, panel lateral fijo de vendedor y modales.
CSS3 y Tailwind CSS
3.4.17
Sistema de diseño responsivo, modo claro y oscuro, variables CSS en :root y capa dinámica de personalización de marca.
JavaScript ES6+
Vanilla JS
Control del estado global, enrutado interno, motores de cálculo WozEngines, sanitizador CSS y renderizado del DOM.
Chart.js
4.4.1
Gráficos interactivos en tableros financieros, ingresos, egresos y analítica comercial.
Lucide Icons
0.460.0
Iconografía vectorial de interfaz reinicializada tras cada renderizado con lucide.createIcons().
Leaflet
1.9.4
Mapas interactivos, coordenadas de propiedades y visualización territorial de loteamientos.
Three.js
r128
Renderizado WebGL de escenas tridimensionales y navegación POV dentro del estudio arquitectónico.
Google Fonts
Roboto y carga dinámica
Tipografía predeterminada del sistema e importación bajo demanda cuando el usuario selecciona otra fuente.
SVG inline
Generado en JS
Indicador circular de meta mensual y curva de cierres de 6 meses dentro del panel lateral del vendedor.

Cómo interactúan la lógica, la información y la interfaz
La arquitectura sigue un flujo unidireccional controlado por JavaScript puro, asegurando coherencia inmediata entre lo que el usuario edita y lo que visualiza en pantalla:
Motores internos de cálculo en WozEngines
La lógica de negocio se encuentra encapsulada en módulos funcionales dentro del objeto ⁠WozEngines⁠ para separar los cálculos matemáticos de las plantillas HTML:
Motor
Funciones principales
Salida que genera
WozEngines.commercial
evaluateSellers, evaluateSalesPipeline, evaluateCampaigns
Propiedades cerradas, volumen vendido, comisiones, embudo y desempeño de campañas.
WozEngines.accounting
computeBalanceSheet, computeFiscalSummary, computeLedger
Balance general, resumen tributario y movimientos de cuentas contables.
WozEngines.paraguayAccounting
buildLibroIvaVentas, buildLibroIvaCompras, buildLibroMayor, buildBankReconciliation, buildComparativeStatements, buildTreasuryDocuments
Libros fiscales, conciliación bancaria, estados comparativos y recibos de tesorería.
WozEngines.paraguayLabor
CONSTANTS_2026, computeRemuneracionCompleta, computeReposo, computeDespidoLiquidacion
Cálculo de salarios, deducciones, subsidios por reposo y liquidación laboral.
WozEngines.finance
analyzeMonth, build30DayCashflow
Análisis mensual de resultados y proyección diaria de flujo de caja a 30 días.
WozEngines.analytics
buildDashboardSeries, buildGeoHeatmapPoints
Series temporales de indicadores y puntos ponderados para mapas de calor.
WozEngines.architecture
computeProjectMathStats, parseStudioCommand
Superficies, métricas geométricas e interpretación de comandos del estudio 2D y 3D.
WozEngines.auditRaffle
auditRaffleEvents
Verificación de integridad y auditoría de eventos y sorteos.

Sistema de internacionalización y variables de país
El objeto ⁠WOZ_COUNTRIES⁠ almacena la configuración de los 18 países soportados. Al cambiar el selector superior, la función de inicialización reevalúa el formato numérico con ⁠Intl.NumberFormat⁠, aplica la tasa de conversión ⁠rateFromPYG⁠, actualiza las etiquetas tributarias en contabilidad y sincroniza el idioma de los títulos mediante ⁠wozT()⁠.
Campos por país en ⁠WOZ_COUNTRIES⁠: ⁠code⁠, ⁠name⁠, ⁠region⁠, ⁠currency⁠, ⁠symbol⁠, ⁠locale⁠, ⁠decimals⁠, ⁠rateFromPYG⁠, ⁠lang⁠, ⁠taxAgency⁠, ⁠taxAgencyShort⁠, ⁠taxIdLabel⁠, ⁠taxIdValue⁠, ⁠bankName⁠, ⁠filingCode⁠, ⁠vatName⁠, ⁠vatRate⁠, ⁠corpTaxName⁠.
Variables CSS, estado de interfaz y almacenamiento local
￼ Variables estructurales en ⁠:root⁠: ⁠--bg-white⁠, ⁠--bg-canvas⁠, ⁠--bg-subtle⁠, ⁠--border-soft⁠, ⁠--text-primary⁠, ⁠--text-secondary⁠, ⁠--accent-blue⁠, ⁠--accent-blue-hover⁠, ⁠--status-green⁠, ⁠--status-orange⁠, ⁠--status-red⁠.
￼ Variables dinámicas de rebranding: ⁠--woz-primary⁠, ⁠--woz-accent⁠, ⁠--woz-primary-tint⁠, ⁠--woz-font⁠, ⁠--woz-font-family⁠, ⁠--woz-radius⁠, ⁠--woz-border-width⁠, ⁠--woz-border-style⁠.
￼ Claves activas en ⁠localStorage⁠: ⁠woz_country⁠, ⁠woz_dark_mode⁠, ⁠woz_manual_stats⁠, ⁠woz_pixel_ids⁠, ⁠woz_studio3d_panels_v29⁠, ⁠woz_wa_api_cfg⁠.
￼ Variables de control en ⁠uiState⁠: ⁠crmSearch⁠, ⁠crmCategory⁠, ⁠crmSub⁠, ⁠propSub⁠, ⁠selectedPropertyCode⁠, ⁠propDetailTab⁠, ⁠studio3dSub⁠, ⁠selected3dProjectId⁠, ⁠studio3dViewMode⁠, ⁠studio3dCamera⁠, ⁠studio3dSelectedRoom⁠, ⁠studio3dWalkthrough⁠, ⁠studio3dFullscreen⁠, ⁠ventasSub⁠, ⁠selectedSellerId⁠, ⁠sellerDetailTab⁠, ⁠readmeTab⁠, ⁠inboxFilter⁠, ⁠selectedConvId⁠, ⁠accTab⁠, ⁠mayorAccountFilter⁠, ⁠treasurySubTab⁠, ⁠rrhhTab⁠, ⁠pyCalcTab⁠, ⁠pyGuideTab⁠, ⁠contractDraft⁠, ⁠finPeriod⁠, ⁠finTab⁠, ⁠finMonth⁠, ⁠mktTab⁠, ⁠webTab⁠, ⁠analyticsPeriod⁠, ⁠taskTab⁠, ⁠aiTab⁠, ⁠configTab⁠, ⁠notifFilter⁠, ⁠wizardStep⁠, ⁠wizardData⁠.
Claves del almacén en memoria DB
El objeto global ⁠DB⁠ mantiene 49 claves organizadas por dominio funcional para facilitar su mapeo directo a tablas reales:
Implementación del panel lateral de vendedor y editor CSS
￼ Panel lateral fijo no bloqueante: ⁠#seller-profile-rail⁠ es un elemento ⁠<aside>⁠ posicionado de techo a piso con ⁠288px⁠ de ancho, sin portada ni capa oscura. Al abrir un vendedor se aplica ⁠body.seller-rail-open⁠, desplazando el margen derecho del contenido principal en escritorio para permitir navegar simultáneamente entre Resumen, Ventas, Contratos y Análisis.
￼ Avatares embebidos de vendedores: el mapa ⁠SELLER_AVATARS⁠ vincula cada identificador ⁠VEN-001⁠ a ⁠VEN-004⁠ con su retrato optimizado en formato JPEG base64, garantizando carga inmediata sin dependencias de enlaces externos.
￼ Editor de código CSS en vivo: superpone un ⁠<textarea>⁠ editable transparente sobre un bloque ⁠<pre>⁠ con coloreado de sintaxis y canal de numeración de líneas sincronizado. Un sanitizador bloquea etiquetas ⁠<script>⁠ y reglas no permitidas antes de inyectar el CSS en el documento.
Estructura preparada para base de datos
La arquitectura del código deja lista la estructura relacional de base de datos para migrar desde el estado en memoria hacia PostgreSQL / Supabase. Todas las tablas utilizan ⁠tenant_id⁠ como clave de aislamiento multiempresa y están previstas para operar con políticas Row Level Security y relaciones de integridad referencial:
Woz Paraguay Holding LLC · Woz Systems
Instagram · WhatsApp · Correo electrónico
