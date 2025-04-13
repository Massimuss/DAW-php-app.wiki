```markdown
# 🏠 **Inici - DAW06: Desplegament d'Aplicacions Web**

Benvinguts al repositori de treball per a la **UF06 de DAW: Desplegament d'Aplicacions Web**. Aquesta wiki recull les instruccions essencials i les bones pràctiques per gestionar correctament el nostre projecte, integrant eines com Git, GitHub, PHP, Java i documentació automàtica.

---

## 📁 **Repositoris de treball**

| Repositori | Descripció |
|-----------|------------|
| [DAW-java-app](https://github.com/el_tuo_usuari/DAW-java-app) | Aplicació Java documentada amb JavaDoc. |
| [DAW-php-app](https://github.com/el_tuo_usuari/DAW-php-app) | Aplicació PHP importada amb fork, documentada amb phpDocumentor. |

---

## 🧰 **Configuració inicial**

### 🔧 Instal·lació de Git

```bash
sudo apt update && sudo apt install git -y
git --version
git config --global user.name "El vostre nom"
git config --global user.email "es.vostre.email@example.com"
```

### 🐙 Creació i clonació de repositoris

1. Crear manualment el repositori `DAW-java-app`.
2. Fer un **fork** de `https://github.com/CarlesCanals/Desplegament-web` i renombrar-lo com `DAW-php-app`.
3. Clonar-lo localment:
   ```bash
   git clone https://github.com/el_vostre_usuari/DAW-php-app
   ```

4. Afegir l'upstream:
   ```bash
   cd DAW-php-app
   git remote add upstream https://github.com/CarlesCanals/Desplegament-web.git
   git remote -v
   ```

---

## 👨‍💻 **Treball amb branques**

### ✅ Crear i canviar a `develop`

```bash
git checkout -b develop
```

### ✅ Afegir nou script PHP

```bash
echo '<?php echo "Hola, aquest és el nou script!"; ?>' > nou.php
git add nou.php
git commit -m "Afegit script nou.php"
git push origin develop
```

---

## 🔀 **Pull Request i resolució de conflictes**

1. Crear un PR de `develop` cap a `main`.
2. Crear un conflicte modificant `nou.php` tant a `main` com a `develop`.
3. Intentar fer `merge`:
   ```bash
   git checkout main
   git merge develop
   ```
4. Resoldre el conflicte manualment, eliminar delimitadors `<<<<<<<`, `=======`, `>>>>>>>`.
5. Finalitzar:
   ```bash
   git add nou.php
   git commit -m "Resolt conflicte"
   git push origin main
   ```

---

## 📜 **Historial de versions**

### Configurar alias `git hist`

Afegir al fitxer `~/.gitconfig`:

```ini
[alias]
  hist = log --graph --decorate --pretty=format:'%C(yellow)%h%Creset - %C(green)(%cd)%Creset %s %C(blue)[%an]%Creset' --date=short
```

### Consultar historial:

```bash
git checkout develop
git hist

git checkout main
git hist
```

---

## 📚 **Documentació del codi**

### PHP → `phpDocumentor`

1. Afegir DocBlocks als scripts.
2. Instal·lar:
   ```bash
   composer global require phpdocumentor/phpdocumentor
   ```
3. Generar:
   ```bash
   phpdoc -d ./ -t ./docs
   ```

### Java → `JavaDoc`

1. Preparar dependències al `pom.xml` si és un projecte Maven.
2. Utilitzar l'opció *Generate JavaDoc* de l'IDE.
3. Fer push a `develop` i crear PR cap a `main`.

---

## 🗃️ **Base de dades per al projecte Java**

```sql
CREATE DATABASE IF NOT EXISTS la_meva_botiga;
USE la_meva_botiga;

CREATE TABLE categories (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nom VARCHAR(50) NOT NULL
);

INSERT INTO categories (nom) VALUES
    ('Electrònics'), ('Roba');

CREATE TABLE productes (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nom VARCHAR(100) NOT NULL,
    descripció TEXT,
    preu DECIMAL(10, 2) NOT NULL,
    categoria_id INT NOT NULL,
    FOREIGN KEY (categoria_id) REFERENCES categories(id)
);

INSERT INTO productes (nom, descripció, preu, categoria_id) VALUES
    ('Laptop', 'Portàtil d\'alta gamma', 1200.00, 1),
    ('Smartphone', 'Telèfon intel·ligent', 800.00, 1),
    ('Camisa', 'Camisa de vestir', 50.00, 2),
    ('Vestit', 'Vestit de nit', 80.00, 2),
    ('Sabates', 'Sabates esportives', 120.00, 2);
```

---

## ✅ **Checklist d'activitats**

- [x] Configurar Git i GitHub
- [x] Clonar i configurar upstream
- [x] Crear script nou.php a develop
- [x] Comprovar funcionament local amb `php -S`
- [x] Crear conflicte entre branques i resoldre'l
- [x] Consultar `git hist`
- [x] Documentar projecte PHP amb phpDocumentor
- [x] Documentar projecte Java amb JavaDoc
```
