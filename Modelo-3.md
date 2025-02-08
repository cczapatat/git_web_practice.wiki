### Punto de Vista de Información: Modelo de Entidades para SaludTech de los Alpes (STA)

#### **Entidades y sus Relaciones**

1. **Entidad: Imagen Médica**
   - **Relaciones con otras entidades:**
     - Relacionada con `Paciente` (una imagen pertenece a un paciente específico).
     - Relacionada con `Modalidad` (cada imagen tiene una modalidad específica, como Rayos X, Resonancia Magnética, etc.).
     - Relacionada con `Región Anatómica` (cada imagen está asociada a una región anatómica del cuerpo).
     - Relacionada con `Patología o Condición` (puede estar asociada a una patología específica, como neumonía o tumor).
     - Relacionada con `Metadatos` (contiene múltiples metadatos que describen la imagen).
   - **Objetos de Valor Asociados:**
     - **Resolución**: Representa la calidad de la imagen.
     - **Contraste**: Indica el nivel de contraste de la imagen.
     - **Dimensionalidad**: Especifica si la imagen es 2D o 3D.
     - **Fase del Escáner**: Describe en qué fase fue tomada la imagen (pre-tratamiento, post-tratamiento, seguimiento).

2. **Entidad: Paciente**
   - **Relaciones con otras entidades:**
     - Relacionada con `Imagen Médica` (un paciente puede tener múltiples imágenes médicas).
     - Relacionada con `Centro de Salud` (el paciente está vinculado al centro de salud donde se generaron las imágenes).
     - Relacionada con `Historial Clínico` (un paciente tiene un historial clínico asociado).
   - **Objetos de Valor Asociados:**
     - **Token Único**: Identificador único generado durante el proceso de anonimización.
     - **Grupo de Edad**: Categoriza al paciente según su rango etario (neonatal, pediátrico, adulto, geriátrico).
     - **Sexo**: Indica el sexo del paciente (masculino, femenino, intersexual).
     - **Etnicidad**: Define la etnia del paciente.

3. **Entidad: Modalidad**
   - **Relaciones con otras entidades:**
     - Relacionada con `Imagen Médica` (cada imagen tiene una modalidad específica).
   - **Objetos de Valor Asociados:**
     - **Tipo**: Indica el tipo de modalidad (Rayos X, Tomografía, Resonancia Magnética, Ultrasonido, etc.).

4. **Entidad: Región Anatómica**
   - **Relaciones con otras entidades:**
     - Relacionada con `Imagen Médica` (cada imagen está asociada a una región anatómica).
   - **Objetos de Valor Asociados:**
     - **Zona Corporal**: Describe la parte específica del cuerpo (cabeza, tórax, abdomen, etc.).

5. **Entidad: Patología o Condición**
   - **Relaciones con otras entidades:**
     - Relacionada con `Imagen Médica` (una imagen puede estar asociada a una patología o condición específica).
   - **Objetos de Valor Asociados:**
     - **Diagnóstico**: Indica si la imagen está relacionada con una enfermedad específica (normal/anormal, benigno/maligno).
     - **Descripción**: Proporciona detalles adicionales sobre la patología o condición.

6. **Entidad: Metadatos**
   - **Relaciones con otras entidades:**
     - Relacionada con `Imagen Médica` (los metadatos describen características adicionales de la imagen).
   - **Objetos de Valor Asociados:**
     - **Entorno Clínico**: Indica dónde se realizó el examen (ambulatorio, UCI, etc.).
     - **Síntomas o Notas Clínicas**: Incluye información adicional sobre síntomas o notas del médico.
     - **Historial del Paciente**: Contiene datos previos sobre condiciones médicas del paciente.

7. **Entidad: Centro de Salud**
   - **Relaciones con otras entidades:**
     - Relacionada con `Paciente` (los pacientes están asociados al centro de salud donde se realizaron los exámenes).
     - Relacionada con `Data Partnership` (los centros de salud son partners que proporcionan datos).
   - **Objetos de Valor Asociados:**
     - **Nombre**: Identifica el centro de salud.
     - **Ubicación**: Indica la ubicación geográfica del centro de salud.

8. **Entidad: Data Partnership**
   - **Relaciones con otras entidades:**
     - Relacionada con `Centro de Salud` (los centros de salud son partners que proveen datos).
     - Relacionada con `Imagen Médica` (las imágenes médicas provienen de los partners).
   - **Objetos de Valor Asociados:**
     - **Nivel de Uso**: Indica cuánto se utilizan los datos proporcionados por el partner.
     - **Pago**: Define el monto que se paga al partner por los datos.

9. **Entidad: Cliente**
   - **Relaciones con otras entidades:**
     - Relacionada con `Desarrolladores de IA` (los clientes pueden ser empresas o desarrolladores independientes).
     - Relacionada con `Data Frame` (los clientes acceden a data frames con imágenes anonimizadas).
   - **Objetos de Valor Asociados:**
     - **Plan de Suscripción**: Indica el tipo de plan seleccionado (Standard, Pro, Enterprise).
     - **Credenciales de Acceso**: Proporciona acceso seguro al sistema.

10. **Entidad: Data Frame**
    - **Relaciones con otras entidades:**
      - Relacionada con `Cliente` (los clientes descargan data frames).
      - Relacionada con `Imagen Médica` (los data frames contienen imágenes anonimizadas).
    - **Objetos de Valor Asociados:**
      - **Formato**: Define el formato del data frame (JSON, DICOM, Parquet).

---

#### **Agregaciones**

**Agregación 1: Captura y Procesamiento de Datos**
- **Entidades Agrupadas:**
  - `Centro de Salud`
  - `Data Partnership`
  - `Imagen Médica`
  - `Metadatos`
- **Descripción:** Esta agregación abarca todas las entidades involucradas en la captura, procesamiento y anonimización de imágenes médicas desde los centros de salud hasta su almacenamiento en la nube.

**Agregación 2: Caracterización de Imágenes**
- **Entidades Agrupadas:**
  - `Modalidad`
  - `Región Anatómica`
  - `Patología o Condición`
  - `Metadatos`
- **Descripción:** Esta agregación agrupa las entidades que describen y caracterizan las imágenes médicas, incluyendo su modalidad, región anatómica y patologías asociadas.

**Agregación 3: Gestión de Clientes**
- **Entidades Agrupadas:**
  - `Cliente`
  - `Data Frame`
  - `Plan de Suscripción`
- **Descripción:** Esta agregación se enfoca en la gestión de clientes y cómo acceden a los datos anonimizados a través de diferentes planes de suscripción.

**Agregación 4: Historia Clínica del Paciente**
- **Entidades Agrupadas:**
  - `Paciente`
  - `Imagen Médica`
  - `Historial Clínico`
- **Descripción:** Esta agregación permite mantener un historial clínico completo del paciente, incluso después de la anonimización, mediante el uso de tokens únicos.

---

### **Resumen del Modelo de Entidades**

El modelo de entidades para SaludTech de los Alpes (STA) se centra en la captura, procesamiento, anonimización y distribución de imágenes médicas y diagnósticos anonimizados. Las principales entidades y sus relaciones se describen arriba, junto con los objetos de valor que definen sus atributos clave.

Las **agregaciones** permiten organizar las entidades en grupos lógicos que representan diferentes aspectos del negocio, facilitando la comprensión y diseño de la solución técnica. Esto asegura que la arquitectura esté alineada con los requisitos funcionales y no funcionales del proyecto, especialmente en cuanto a escalabilidad, seguridad y cumplimiento normativo.