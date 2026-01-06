# Release Notes – pre-commit-vauxoo 8.2.21

Este release se centra principalmente en **nuevos checks**, **mejoras de autofix**

---

## 📌 Contexto del proyecto

- Repositorio principal: https://github.com/vauxoo/pre-commit-vauxoo
- Paquete PyPI: https://pypi.org/project/pre-commit-vauxoo/8.2.21
- Fuente mayoritaria de cambios: https://github.com/OCA/odoo-pre-commit-hooks

---

## ✨ Cambios más relevantes

### ✔ Nuevos checks habilitados / actualizados

#### 1. `use-header-comments`
Elimina encabezados comentados innecesarios en archivos Python.

**Antes**
```python
# ---------------------------------------------------------
# Archivo de ejemplo
# ---------------------------------------------------------

def foo():
    return 1
```

**Después (autofix)**
```python
def foo():
    return 1
```

---

#### 2. `unused-logger` (con autofix)
Detecta y elimina `_logger` cuando no se utiliza.

**Antes**
```python
import logging
_logger = logging.getLogger(__name__)

def foo():
    return 1
```

**Después**
```python

def foo():
    return 1
```

---

#### 3. `xml-id-position-first`
Fuerza que el atributo `id` sea el primero en nodos `<record>` y `<template>`.

**Antes**
```xml
<record model="ir.model" name="model_one" id="model_one">
```

**Después**
```xml
<record id="model_one" model="ir.model" name="model_one">
```

---

#### 4. `xml-field-bool-without-eval` / `xml-field-number-without-eval`
Evita valores literales incorrectos en XML de Odoo.

**Antes**
```xml
<field name="active">True</field>
```

**Después**
```xml
<field name="active" eval="True" />
```

---

#### 5. `xml-template-prettier-incompatible`
Detecta estructuras XML incompatibles con Prettier (no autofixable).

> ⚠️ Este check **solo reporta**, no modifica el archivo.

Este check detecta casos en los que el autofix podría agregar textos adicionales inesperados

Aquí es probable que no estén considerados todos los casos, pero se puede ir detectando nuevos casos en la marcha para considerarlos.

---

## 🛠 Mejoras en Autofix

- Mejor compatibilidad de **Prettier con XML de Odoo**
- Uso correcto del `.prettierrc` del proyecto
- Mejor manejo de QWeb y XML anidado
- Reducción de ejecuciones duplicadas de hooks

---

## 🧩 Formato e indentación XML (NUEVO ESTÁNDAR)

A partir de este release, el formato XML queda **homogeneizado**.

### 🔴 Antes (mal indentado)

```xml
<odoo>
<record id="view_partner_form" model="ir.ui.view">
<field name="name">res.partner.form</field>
<field name="model">res.partner</field>
<field name="arch" type="xml">
<form string="Partners">
<sheet>
<group>
<field name="name"/>
<field name="email"/>
</group>
</sheet>
</form>
</field>
</record>
</odoo>
```

---

### 🟢 Después (pre-commit-vauxoo / OCA)

```xml
<odoo>
    <record id="view_partner_form" model="ir.ui.view">
        <field name="name">res.partner.form</field>
        <field name="model">res.partner</field>
        <field name="arch" type="xml">
            <form string="Partners">
                <sheet>
                    <group>
                        <field name="name" />
                        <field name="email" />
                    </group>
                </sheet>
            </form>
        </field>
    </record>
</odoo>
```

### 📐 Reglas aplicadas

| Regla | Valor |
|------|------|
| Indentación | 4 espacios |
| Tabs | ❌ No permitidos |
| Self-closing tags | `<field />` |
| Orden de atributos | `id` primero |
| Compatibilidad QWeb | ✔ |

---

## 🧪 QWeb – `<template>`

**Antes**
```xml
<template id="my_template">
<t t-foreach="docs" t-as="o">
<div>
<span t-esc="o.name"/>
</div>
</t>
</template>
```

**Después**
```xml
<template id="my_template">
    <t t-foreach="docs" t-as="o">
        <div>
            <span t-esc="o.name" />
        </div>
    </t>
</template>
```

---

## 📦 Otros checks heredados de OCA relevantes

| Check | Acción |
|------|-------|
| `xml-duplicate-record-id` | Detecta IDs duplicados |
| `xml-deprecated-openerp-node` | Reemplaza `<openerp>` por `<odoo>` |
| `xml-header-missing` | Exige header XML válido |
| `prefer-readme-rst` | Recomienda README.rst |

---

## ⚠️ Nota importante

Este release fue marcado como **yanked** debido a que algunos autofixes pueden ser **demasiado agresivos** en proyectos legacy.

👉 Se recomienda:
- Probar en ramas locales
- Ejecutar primero con `--all-files`
- Revisar diffs antes de hacer commit

---

## ✅ Resumen ejecutivo

- Nuevos checks con autofix (Python + XML)
- Indentación XML estandarizada
- Mejor integración con OCA
- Base sólida para futuros autofixes

---

📎 *Este documento es apto para GitHub Wiki*

