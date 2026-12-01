# HyperFrame

Gravador de tela para Windows. O workflow do GitHub Actions compila o instalador x64 em um runner Windows e publica o `HyperFrame-Setup-1.4.0.exe` como pré-lançamento. O FFmpeg Essentials 9.1 é baixado durante a compilação, verificado por SHA-256 e incluído no único Setup. Consulte o workflow para status e artefatos. O executável ainda precisa de testes de captura, áudio WASAPI e desempenho em um PC Windows físico.
