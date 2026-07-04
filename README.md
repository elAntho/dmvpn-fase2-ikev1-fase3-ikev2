# 🌐 DMVPN: Dynamic Multipoint VPN (Fase 2 con IKEv1 y Fase 3 con IKEv2)


## 👨‍💻 Información del Proyecto
* **Autor:** Anthony de los Santos
* **Matrícula:** 2025-1335
* **Institución:** Instituto Tecnológico de Las Américas (ITLA)
* **🎥 Demostración en YouTube:** https://youtu.be/72Z4ZLZu0uw 

---

## 📖 Breve Definición
**DMVPN (Dynamic Multipoint VPN)** es una solución de software de Cisco que permite construir una red corporativa escalable y altamente dinámica conectando múltiples sucursales (*Spokes*) a una oficina central (*Hub*) sin la necesidad de configurar manualmente túneles estáticos individuales entre cada punto de la red.

La tecnología combina tres elementos fundamentales:
1. **mGRE (Multipoint GRE):** Permite que una sola interfaz lógica del router soporte múltiples túneles GRE simultáneos.
2. **NHRP (Next Hop Resolution Protocol):** Actúa como un "servidor DNS de enrutamiento", permitiendo a los dispositivos descubrir dinámicamente las direcciones IP públicas reales de las otras sucursales.
3. **IPSec + Enrutamiento Dinámico (EIGRP):** Protege la carga útil con encriptación robusta y distribuye las redes LAN automáticamente.

### ⚖️ Diferencia Técnica: Fase 2 vs Fase 3
* **DMVPN Fase 2 (Implementada con IKEv1):** Soporta túneles directos entre sucursales (*Spoke-to-Spoke*). Para lograrlo, el Hub debe preservar la dirección del siguiente salto original en las actualizaciones de enrutamiento (`no ip next-hop-self eigrp 1`). Esto obliga a que cada Spoke mantenga la tabla de rutas completa de toda la organización en su memoria, lo cual exige mayores recursos de hardware en redes grandes.
* **DMVPN Fase 3 (Implementada con IKEv2):** Optimiza drásticamente el uso de recursos. Los Spokes pueden operar con una simple ruta resumida o ruta por defecto hacia el Hub. Cuando un Spoke intenta enviar tráfico a otra sucursal, el Hub le envía un mensaje de redirección (**NHRP Redirect**), lo que activa al Spoke para consultar el NHS y generar un atajo dinámico en caché (**NHRP Shortcut / Ruta con bandera `H`**) para comunicarse directamente *Spoke-to-Spoke*, reduciendo la carga en la CPU y en la memoria del equipo.

---

## ⚙️ Descripción y Detalles de Funcionamiento en la Topología
En este laboratorio se ha desplegado y comprobado la arquitectura punto a multipunto interconectando un enrutador central **R-1 (Hub)** y dos sucursales remotas **R-2 (Spoke 1)** y **R-3 (Spoke 2)**, transitando por la infraestructura pública del enrutador core **R-ISP**. Todo el direccionamiento se ha basado en la matrícula **2025-1335**.

### 🗺️ Parámetros Operativos del Entorno:
* **Asignación de Roles:**
  * **Hub (NHS - Next Hop Server):** Enrutador R-1 (`25.35.1.2/30`) | LAN: `192.133.10.0/24`
  * **Spoke 1 (NHC - Next Hop Client):** Enrutador R-2 (`25.35.2.2/30`) | LAN: `192.133.20.0/24`
  * **Spoke 2 (NHC - Next Hop Client):** Enrutador R-3 (`25.35.3.2/30`) | LAN: `192.133.30.0/24`
* **Direccionamiento de la Nube mGRE:**
  * `10.100.100.0/24` con **Network-ID 100** para el escenario de la **Fase 2 (IKEv1)**.
  * `172.16.1.0/24` con **Network-ID 1** para el escenario de la **Fase 3 (IKEv2)**.
* **Enrutamiento Dinámico (EIGRP AS 1):** Se deshabilitó el horizonte dividido en la interfaz mGRE del Hub (`no ip split-horizon eigrp 1`) para permitir que las rutas publicitadas por el Spoke 1 puedan ser reenviadas y aprendidas por el Spoke 2.
* **Comprobación de Atajos (Shortcuts):** Al ejecutar un `traceroute` desde la estación en LAN 2 (`192.133.20.10`) hacia LAN 3 (`192.133.30.10`), se demostró que el primer paquete viaja a través del Hub, pero inmediatamente después, el proceso NHRP construye el túnel dinámico *Spoke-to-Spoke*, permitiendo que el flujo de datos posterior salte de forma directa entre ambas sucursales sin sobrecargar el enrutador central.
