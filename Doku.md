# Projekt: LEGO Star Wars Web-App

## Beschreibung
Die LEGO Star Wars Web-App ist eine interaktive Webseite, die verschiedene Funktionen und Inhalte rund um das Thema LEGO Star Wars bietet. Dazu gehören Animationen, eine Fotogalerie, Videos und eine benutzerfreundliche Navigation. Die App verwendet React als Framework und GSAP für Animationen.

---

## Verzeichnisstruktur

### Komponenten
- **Navbar**: Navigationsleiste zur Steuerung der App.
- **Footer**: Footer mit Links und Copyright-Hinweisen.
- **FotoGallery**: Galeriekomponente zur Anzeige von LEGO-Fotos.
- **VideoPlayer**: Videoplayer-Komponente zur Darstellung von Videos.
- **LegoAnimation**: Animierte Darstellung von LEGO-Steinen.

### Seiten
- **Home**: Startseite mit LEGO-Animation.
- **Foto**: Fotoseite mit einer Galerie von LEGO-Sets und eigenen Kreationen (MOCs).
- **Video**: Seite mit einem eingebetteten LEGO Star Wars Stop-Motion-Video.
- **About**: Informationsseite über die App und ihre Funktionen.

---

## Funktionen und Features

### 1. LEGO-Animation (Home-Seite)
Die Startseite zeigt eine Animation von LEGO-Steinen, die von oben nach unten fallen. Die Animation verwendet GSAP und unterstützt verschiedene LEGO-Steinfarben (rot, blau, standard).

Code-Beispiel:
```jsx
useEffect(() => {
  gsap.fromTo(
    brickRef.current,
    {
      y: positionY,
      x: `${positionX}vw`,
      rotation: 1,
      opacity: 1,
    },
    {
      y: '100vh',
      rotation: 100,
      opacity: 1,
      duration: 5,
      delay: delay,
      ease: 'power1.in',
    }
  );
}, [delay, positionX, positionY]);
```

### 2. Fotogalerie (Foto-Seite)
Die Fotogalerie zeigt LEGO-Sets und "My Own Creations" (MOCs). Es gibt ein modales Overlay, das bei Klick auf ein Bild angezeigt wird.

- **Sets**: Enthält Fotos von LEGO-Sets.
- **MOCs**: Enthält Bilder von eigenen LEGO-Kreationen.

Besonderheiten:
- Responsives Design.
- Modal-Overlay zur Bildvorschau.

### 3. Videoplayer (Video-Seite)
Der Videoplayer spielt ein Stop-Motion-Video mit LEGO Star Wars ab. Das Video wird lokal gehostet.

Code-Beispiel:
```jsx
<VideoPlayer
  videoUrl={video}
  title="Lego Star Wars Stop Motion inspiriert von Star Wars Episode III Rache der Sith"
/>
```

### 4. Navigation
Die Navigation erfolgt über die Navbar, die mit React Router Links für Seiten bereitstellt:
- Home
- Fotos
- Video
- About

Code-Beispiel:
```jsx
<nav className="bg-white shadow-md py-6">
  <div className="max-w-7xl mx-auto px-10 flex justify-end">
    <div className="flex space-x-6">
      <Link to="/" className="text-gray-700 text-lg font-semibold hover:text-gray-400">Home</Link>
      <Link to="/foto" className="text-gray-700 text-lg font-semibold hover:text-gray-400">Fotos</Link>
      <Link to="/video" className="text-gray-700 text-lg font-semibold hover:text-gray-400">Film</Link>
      <Link to="/about" className="text-gray-700 text-lg font-semibold hover:text-gray-400">About</Link>
    </div>
  </div>
</nav>
```

### 5. Footer
Der Footer enthält Links zu den Hauptseiten und zeigt das aktuelle Jahr im Copyright-Bereich an.

---

## Technologien
- **React**: Frontend-Framework für die Benutzeroberfläche.
- **GSAP**: Animationen für LEGO-Steine.
- **React Router**: Navigation zwischen den Seiten.
- **Tailwind CSS**: Styling der Komponenten.

---



