# Prompts para Google Stitch – MiDosis (alineados a iR_Calculate)

## Cómo usarlos
1. Pegue primero el **Prompt base** (una sola vez por proyecto, o al inicio de cada pantalla).
2. Luego pegue el prompt de **una pantalla** a la vez.
3. En el DESIGN.md cambie el primario a `#0284C7` (el texto decía `#0284C7`, pero los tokens usaban `#006194`).
4. Si Stitch vuelve a inventar renal, hospital, "guías" o fármacos que no están abajo, pegue el recordatorio final.

---

## Prompt base (reglas para todas las pantallas)

App móvil "MiDosis": calculadora de dosis de medicamentos para personal de salud (médicos, practicantes y demás personal de salud) de un consultorio médico independiente. Idioma: español (Perú). Estilo "Clinical Precision": fuente Inter, fondo #F8FAFC, tarjetas blancas con borde #E2E8F0, esquinas redondeadas, color primario #0284C7, secundario #2563EB, texto #0F172A, texto secundario #64748B, alertas en rojo #EF4444 con fondo #FEF2F2 y borde de 1.5 px, advertencias en ámbar #F59E0B. Barra inferior con 4 pestañas: Calcular, Historial, Fármacos, Perfil. Botón principal de 52 px de alto. Logo: cuadrado azul redondeado con una cruz blanca.

REGLAS DE CONTENIDO (obligatorias):
- La app solo calcula con **peso (kg)** o **edad (años)**. NO uses función renal, eGFR, aclaramiento de creatinina, superficie corporal, población neonatal/pediátrica/adulto, ni edad en meses.
- NO inventes guías clínicas (IDSA, KDIGO, etc.), niveles plasmáticos, contraindicaciones, interacciones, "HIPAA", "cifrado 256-bit", ni nombres de hospitales o servicios.
- Los únicos medicamentos permitidos son los de la lista de abajo. Las únicas alertas permitidas son: dosis máxima (solo Dexametasona, máximo 20 mL) y "dosis pendiente de validar con el médico asesor".
- Tres formas farmacéuticas con cálculo por peso: **Jarabe**, **Gotas**, **Ampolla (inyectable)**; y una consulta **Jarabe por edad**.

Medicamentos de ejemplo permitidos:
- Jarabe: Paracetamol 10 mg/kg (120 mg/5 mL, c/8 h x 3 d), Ibuprofeno 10 mg/kg (100 mg/5 mL, c/8 h x 3 d), Amoxicilina 16,7 mg/kg (250 mg/5 mL, c/8 h x 7 d), Dexametasona 0,3 mg/kg (2 mg/5 mL, c/24 h, máx. 20 mL).
- Gotas: Paracetamol 10 mg/kg/dosis (100 mg/mL, 20 gotas/mL), Ibuprofeno 8 mg/kg/dosis (40 mg/mL, 20 gotas/mL).
- Ampolla: Ceftriaxona 20 mg/kg (100 mg/mL), Gentamicina 2,5 mg/kg (80 mg/mL).
- Jarabe por edad: Dextrometorfano, Cloperastina, Hedera helix, Acetilcisteína, Lactulosa (con rangos de edad en años).

---

## Pantalla 1 – Inicio de sesión
Pantalla de login. Logo MiDosis centrado, título "MiDosis", subtítulo "Cálculo de dosis de medicamentos por peso y edad". Tarjeta con título "Acceso del personal de salud", campo "Colegiatura o correo" (placeholder "CMP 12345 o correo"), campo "Contraseña" con botón mostrar/ocultar, botón principal "Iniciar sesión". Debajo, separador "o" y botón secundario "Continuar como invitado". Texto pequeño: "Prototipo académico. El acceso es de demostración y aún no se verifica con un servidor." Sin biometría, sin "Verificado", sin insignias de seguridad ni de cumplimiento normativo.

## Pantalla 2 – Nuevo cálculo (por peso)
Encabezado "Nuevo cálculo". Control segmentado superior: "Por peso" (activo) | "Por edad". Tarjeta "Presentación" con control segmentado Jarabe | Gotas | Ampolla. Tarjeta "Datos del paciente": campo "Peso corporal" con sufijo "kg", botones − y + de 1 kg, texto de rango "0,5 – 200 kg"; selector "Medicamento y dosis" (ej. "Dexametasona · 0.3 mg/kg · 2 mg / 5 mL · C/24 x 1-3d"). Tarjeta gris "Previsualización" con el resumen en una línea (peso, medicamento, dosis, presentación). Botón principal "Calcular dosis". Sin campo de edad, sin eGFR, sin "población objetivo".

## Pantalla 3 – Nuevo cálculo (por edad)
Misma pantalla con "Por edad" activo. Selector "Medicamento" (Dextrometorfano, Cloperastina, Hedera helix, Acetilcisteína, Lactulosa), campo "Edad del paciente" con sufijo "años" y botones − y +, botón "Consultar dosis". Debajo, una tarjeta de resultado de ejemplo: "4 – 6 años · DEXTROMETORFANO", valor grande "0,83 – 2,5 mL", chip "4 – 8 h", y filas Dosis "2,5 – 7,5 mg", Presentación "15 mg/5 mL", Duración "5 – 7 días (máx. 7 d)", Indicación "Tos irritativa", Mecanismo "Acción central". Botón "Guardar en historial".

## Pantalla 4 – Resultado del cálculo (con alerta)
Encabezado con botón volver y título "Resultado del cálculo". Banner rojo arriba: "ALERTA DE DOSIS MÁXIMA – 22,50 mL supera el máximo registrado de 20 mL para este medicamento." Tarjeta principal: ícono, "Jarabe", "Dexametasona", chip rojo "Sobre el máximo". Caja azul clara con "Dosis calculada" y el valor enorme "22,50 mL", chip "C/24 x 1-3 d". Barra de límite: "Límite registrado: 20 mL", barra roja llena, "0 mL – 22,50 mL calculado – 20 mL". Tres cuadros: Peso "30 kg", Dosis "0,3 mg/kg", Total "9,00 mg". Fila "Presentación: 2 mg / 5 mL". Tarjeta "Cómo se calculó" con la fórmula en fuente monoespaciada: "(30,0 kg × 0.3 mg/kg ÷ 2 mg) × 5 mL = 22,50 mL". Botones: "Guardar en historial" (principal), "Copiar resumen" (secundario), "Hacer otro cálculo" (texto). Pie: "Verifica siempre con tu criterio clínico."

## Pantalla 5 – Resultado sin alerta (Ampolla)
Igual que la pantalla 4, sin banner rojo, para Ceftriaxona 20 kg: chip verde "Calculado", valor "4,00 mL", fila adicional "Dosis total: 400 mg", fórmula "Dosis total = 20,0 kg × 20 mg/kg = 400 mg; volumen = 400 mg ÷ 100 mg/mL = 4 mL". Un aviso ámbar: "Este medicamento tiene dos esquemas de dosis en la base de datos. Pendiente de validar con el médico asesor."

## Pantalla 6 – Historial
Buscador "Buscar medicamento o paciente…". Chips: Hoy, Esta semana, Mes, Todo. Tarjeta resumen azul clara "Registro local: 3 cálculos" con chips "1 con alerta" y "1 por edad". Lista de tarjetas con: ícono, nombre del medicamento, fecha y hora, forma farmacéutica, fila "25 kg" o "5 años", resultado grande ("12,50 mL"), fórmula pequeña monoespaciada, y botones "Recalcular" y papelera. Estado vacío: "Aún no hay cálculos guardados". Pie: "Los cálculos se guardan solo en este dispositivo." Sin ID de paciente, sin nombres de servicios, sin "exportar PDF".

## Pantalla 7 – Fármacos
Buscador "Buscar medicamento…". Chips: Todos, Jarabe, Por edad, Gotas, Ampolla. Lista alfabética de medicamentos (Acetilcisteína, Aciclovir, Adrenalina, Amikacina, Amoxicilina…), cada fila con ícono, nombre, formas ("Jarabe · Gotas") y cantidad de esquemas, con flecha.

## Pantalla 8 – Ficha de medicamento
Encabezado con volver y "Ficha de medicamento". Tarjeta con "Dexametasona" y chip "Jarabe". Tarjeta "Esquemas registrados" con cada esquema: "0,3 mg/kg", "2 mg / 5 mL · Frecuencia C/24 x 1-3 d" y botón "Calcular". Aviso gris: "Max 20 mL". Sin pestañas de ajuste renal, monitoreo ni contraindicaciones, sin fotografías de ampollas ni de bombas de infusión.

## Pantalla 9 – Perfil
Tarjeta con avatar, nombre y chip de rol. Tarjeta "Rol de uso": segmentado Médico | Practicante | Salud. Tarjeta "Base de datos – iR_Calculate" con filas: Jarabe por peso 36, Jarabe por edad 16, Gotas 11, Ampolla 18, Total 81. Tarjeta "Verificación del sistema (CP01–CP08)" con botón "Ejecutar pruebas" y tabla Caso / Esperado / Obtenido / Estado. Botón secundario "Cerrar sesión". Pie: "MiDosis · Prototipo académico".

---

## Recordatorio para pegar si Stitch se desvía
"Corrige la pantalla: elimina todo lo relacionado con función renal, eGFR, ajuste renal, población neonatal/pediátrica/adulto, edad en meses, guías IDSA/KDIGO, HIPAA, hospital y niveles plasmáticos. Usa solo peso en kg o edad en años y únicamente los medicamentos listados. Mantén el estilo y el color primario #0284C7."

## Qué conviene validar antes de capturar
- Los valores de los ejemplos coinciden con iR_Calculate (Dexametasona 30 kg = 22,50 mL; Ceftriaxona 20 kg = 400 mg = 4,00 mL; Dextrometorfano 4–6 años = 0,83–2,5 mL).
- Los esquemas duplicados (Cefuroxima, Ceftriaxona, Metamizol, Diazepam) siguen pendientes de validar con el médico asesor.
