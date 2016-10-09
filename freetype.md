##FreeType
repository https://github.com/oxygine/oxygine-freetype

include header:
```cpp
#include "ResFontFT.h"
```

initialize
```cpp
ResFontFT::initLibrary();
```

declare your font in resources.xml
```xml
<ftfont id="main" file="verdana.ttf" />
```

use
```cpp

ResFont *font = resources.getResFont("main");

spTextField text = new TextField();
text->attachTo(getStage());
text->setFont(font);
text->setFontSize(30);
text->setText("Hello World!");
```

release
```cpp
ResFontFT::freeLibrary();
```