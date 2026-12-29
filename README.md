# HENKER

Verzerrer für Kick, Rumble, Drums und alles drumherum. Als VST3-Plugin und als eigenes Programm für Windows.

**[HENKER Setup.exe herunterladen](https://github.com/jsteiner4000/HENKER/raw/main/HENKER%20Setup.exe)**

## Was es macht

HENKER zerrt so, wie analoge Geräte es tun: erst warm, dann dicht, dann richtig kaputt. Die Lautstärke bleibt dabei ungefähr gleich, damit du den Klang hörst und nicht nur den Pegel.

- **DRIVE**: wie stark verzerrt wird
- **PUNISH**: legt 20 dB obendrauf
- **A, E, N, T, P**: fünf Charaktere – glatt, fett, bissig, warm, brutal
- **LOW CUT** mit **THUMP**: räumt unten auf, THUMP hebt den Bass direkt darüber wieder an
- **TONE**: dunkler oder heller
- **HIGH CUT** mit **STEEP**: nimmt oben weg, mit STEEP deutlich steiler
- **MIX**: Original und Verzerrung mischen
- **AUTO**: gleicht die Lautstärke von selbst aus
- **65 Vorlagen** für Kick, Rumble und Bass, Drums, Snare und Hats, Synths, Vocals, paralleles Beimischen und mehr. Eigene kannst du speichern.

## Wie es arbeitet

Das Signal läuft durch Low Cut und Tone in eine nachgebildete Röhren- oder Transistorstufe. Die reagiert auf die Lautstärke: Lauter gespielt zerrt mehr. Intern wird mit achtfacher Abtastrate gerechnet, damit kaum digitale Störtöne entstehen. Danach kommen High Cut, Lautstärkeausgleich und Mix.

## Installieren

1. FL Studio schließen und `HENKER Setup.exe` starten.
2. Das Setup ist nicht signiert. Meldet sich Windows mit „Der Computer wurde durch Windows geschützt“, auf *Weitere Informationen* und dann *Trotzdem ausführen* klicken.
3. In FL Studio: *Options > Manage plugins > Find installed plugins*.

Ohne DAW: HENKER aus dem Startmenü öffnen, Audiodatei reinziehen, abspielen, als WAV speichern.

Entfernen geht wie bei jedem Programm über die Windows-Einstellungen unter *Apps*. Eigene Vorlagen in *Dokumente\HENKER* bleiben dabei liegen.

Läuft unter Windows 10 und 11, 64 Bit.

## Rechte

Kein Open Source. Der Quellcode ist nicht veröffentlicht, alle Rechte vorbehalten.

## Fremde Bausteine

Gebaut mit [JUCE](https://juce.com) und dem VST 3 SDK von Steinberg. VST ist eine eingetragene Marke der Steinberg Media Technologies GmbH. Audiodateien und Bilder öffnen FLAC, Ogg Vorbis, libpng und Software der Independent JPEG Group. Die folgenden Lizenztexte gelten nur für diese Bausteine, nicht für HENKER:

<details>
<summary>VST 3 SDK: MIT License</summary>

```
MIT License

Copyright (c) 2026, Steinberg Media Technologies GmbH

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>

<details>
<summary>FLAC: BSD License</summary>

```
libFLAC - Free Lossless Audio Codec library
Copyright (C) 2000-2009  Josh Coalson
Copyright (C) 2011-2023  Xiph.Org Foundation

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions
are met:

- Redistributions of source code must retain the above copyright
notice, this list of conditions and the following disclaimer.

- Redistributions in binary form must reproduce the above copyright
notice, this list of conditions and the following disclaimer in the
documentation and/or other materials provided with the distribution.

- Neither the name of the Xiph.Org Foundation nor the names of its
contributors may be used to endorse or promote products derived from
this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS
``AS IS'' AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR
A PARTICULAR PURPOSE ARE DISCLAIMED.  IN NO EVENT SHALL THE FOUNDATION OR
CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL,
EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO,
PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR
PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF
LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING
NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

</details>

<details>
<summary>Ogg Vorbis: BSD License</summary>

```
Copyright (c) 2002-2020 Xiph.org Foundation

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions
are met:

- Redistributions of source code must retain the above copyright
notice, this list of conditions and the following disclaimer.

- Redistributions in binary form must reproduce the above copyright
notice, this list of conditions and the following disclaimer in the
documentation and/or other materials provided with the distribution.

- Neither the name of the Xiph.org Foundation nor the names of its
contributors may be used to endorse or promote products derived from
this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS
``AS IS'' AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR
A PARTICULAR PURPOSE ARE DISCLAIMED.  IN NO EVENT SHALL THE FOUNDATION
OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY
THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

</details>
