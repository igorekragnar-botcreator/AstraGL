AstraGL — OpenGL поверх Vulkan (Zink) для Android
===================================================

AstraGL — переименованный и слегка доработанный форк Mesa 23.1
(`artdeell/zink-mesa <https://github.com/artdeell/zink-mesa>`_), который собирает
Gallium-драйвер **Zink** в одну библиотеку ``libOSMesa.so``: OpenGL-вызовы
исполняются поверх любого Vulkan-драйвера устройства. Предназначен для
встраивания в Minecraft-лаунчеры на Android (PojavLauncher и его форки) —
как renderer «Zink (Vulkan)» вместо системного GLES / gl4es.

Дерево исходников — это Mesa. Всё, что перечислено ниже, находится в
небольшом наборе файлов поверх upstream.

Отличия от vanilla Mesa
----------------------

* Безбуферный OSMesa-фронтенд — ``src/gallium/frontends/osmesa/osmesa_bufferless.c``
  вместо классического ``osmesa.c``: контекст рендерит напрямую в поверхность
  Vulkan, без копирования через пользовательский буфер.
* ``VULKAN_PTR`` — если переменная окружения задана (hex-указатель на уже
  загруженный ``libvulkan.so``), Zink использует этот указатель вместо
  ``dlopen``. Указатель и результат парсинга логируются через ``mesa_logi``.
* Vulkan instance не требует поддержки imageless framebuffers (нужно для
  старых мобильных драйверов).
* dmabuf отключён на Android; ``HAVE_DL_ITERATE_PHDR`` определяется только
  при сборке Intel Vulkan-драйверов.
* Заглушки Android-библиотек (``src/android_stub``): ``cutils`` и ``backtrace``
  собираются как статические, остальные — как shared.

Сборка (GitHub Actions)
-----------------------

Workflow **«AstraGL · Build Android»** (``.github/workflows/android.yml``)
запускается на push / pull request и вручную (``workflow_dispatch``).
Матрица: ``arm32`` (armv7a), ``aarch64``, ``x86_64``; SDK 26.

В артефакте ``AstraGL_<arch>`` лежит ``lib/`` с двумя файлами:

* ``libOSMesa_unstripped.so.8`` — с символами (для отладки);
* ``libOSMesa.so.8`` — та же библиотека после ``llvm-strip --strip-unneeded``.

При ручном запуске можно выбрать ``buildtype``: ``release`` (по умолчанию,
без assert'ов и без ``-g`` — быстрее и легче всего), ``debugoptimized`` или ``debug``.
Кросс-файл (``android-cross-file.tmp``) везде добавляет ``-O3``, поэтому
разница между вариантами — в основном в asserts (``b_ndebug``) и ``-g``.
Как и в оригинале, ``cpu_family`` в кросс-файле жёстко задан как ``arm`` для всех
архитектур.

Соответствие артефактов и ABI Android:

============ ========================= ==================
Артефакт     ANDROID_TARGET             ABI в APK
============ ========================= ==================
``arm32``    armv7a-linux-androideabi   ``armeabi-v7a``
``aarch64``  aarch64-linux-android      ``arm64-v8a``
``x86_64``   x86_64-linux-android       ``x86_64``
============ ========================= ==================

Сборка локально (Linux / WSL, NDK)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Шаги повторяют workflow:

.. code-block:: sh

  export ANDROID_NDK_ROOT=/path/to/android-ndk
  export ANDROID_TARGET=aarch64-linux-android   # или armv7a-linux-androideabi / x86_64-linux-android
  sudo apt install -y meson ninja-build pkg-config libxrandr-dev libxxf86vm-dev \
       libxcb-*-dev libx11-xcb-dev libxfixes-dev libdrm-dev libx11-dev
  python3 -m pip install mako
  ln -s vulkan_android.pc vulkan.pc
  cp -R /usr/include/X11 include/ && cp -R /usr/include/xcb include/ && cp -R /usr/include/GL/* include/GL/
  bash android-cross-file-gen.sh          # -> /tmp/generated-cross-file
  meson build-android --prefix=/tmp/mesa --cross-file /tmp/generated-cross-file \
       --buildtype debug \
       -Dplatforms=android -Dplatform-sdk-version=26 -Dandroid-stub=true \
       -Dllvm=disabled -Dxlib-lease=disabled -Degl=disabled -Dgbm=disabled \
       -Dglx=disabled -Dglx-direct=true -Dopengl=true -Dosmesa=true \
       -Dvulkan-drivers= -Dgallium-drivers=zink -Dshared-glapi=false
  ninja -C build-android install

iOS: workflow **«AstraGL · Build iOS»** собирает ``libOSMesa.8.dylib`` через MoltenVK
(``ios-aarch64`` кросс-файл). ``macos.yml`` — upstream CI Mesa, не менялся.

Импорт в Minecraft-лаунчер для Android
--------------------------------------

Ниже — на примере **PojavLauncher** (ветка ``v3_openjdk``); его форки
(Astra-Launcher и т. п.) устроены так же. В PojavLauncher renderer
«Zink (Vulkan) - (all versions, mid)» — это внутреннее имя ``vulkan_zink``:
при запуске лаунчер делает ``dlopen("libOSMesa.so")``, ставит
``MESA_LOADER_DRIVER_OVERRIDE=zink`` и передаёт библиотеку LWJGL3 через
``-Dorg.lwjgl.opengl.libname``. Если ``libOSMesa.so`` не загрузился —
лаунчер молча откатывается на gl4es.

1. Получите ``libOSMesa.so.8``: скачайте артефакт ``AstraGL_<arch>`` со страницы
   **Actions** вашего репозитория (или соберите локально, см. выше).
   Для обычных телефонов — ``aarch64``.
2. Переименуйте файл в ``libOSMesa.so`` — Android не поддерживает версионные
   суффиксы в именах нативных библиотек; внутренний SONAME ``libOSMesa.so.8``
   при этом остаётся, и ``dlopen`` по имени на него не смотрит.
3. В дереве лаунчера замените файл в папке нужного ABI::

     app_pojavlauncher/src/main/jniLibs/arm64-v8a/libOSMesa.so      # aarch64
     app_pojavlauncher/src/main/jniLibs/armeabi-v7a/libOSMesa.so    # arm32
     app_pojavlauncher/src/main/jniLibs/x86_64/libOSMesa.so         # x86_64 (если есть)

   Файл лежит в git лаунчера как есть, никакой Gradle-магии для него нет;
   в ``build.gradle`` у PojavLauncher включён ``useLegacyPackaging = true``,
   поэтому библиотеки распаковываются в ``nativeLibraryDir`` и подхватываются
   по имени из ``LD_LIBRARY_PATH``.
4. Пересоберите APK (``./gradlew :app_pojavlauncher:assembleDebug``) и установите.
5. В лаунчере: **Настройки → Renderer → «Zink (Vulkan)»**. Запустите игру.
6. Проверка, что загрузился именно AstraGL: в логе лаунчера
   (``.pojavlauncher/latestlog`` / logcat, тег ``RENDER_LIBRARY``) должна быть
   строка ``libOSMesa.so`` без сообщения
   ``Failed to load renderer ... Falling back to GL4ES``.

Без пересборки APK подменить ``libOSMesa.so`` в штатном PojavLauncher нельзя —
библиотека лежит внутри приложения, а ``LD_LIBRARY_PATH`` лаунчер собирает
только из каталогов JVM и ``nativeLibraryDir``.

Выбор Vulkan-драйвера
~~~~~~~~~~~~~~~~~~~~~

AstraGL сам не содержит Vulkan-драйвер — он берёт то, что даст лаунчер:

* PojavLauncher на Adreno по умолчанию грузит Turnip (``POJAV_LOAD_TURNIP=1``);
  галка **«Use system Vulkan driver»** в настройках отключает это.
  На других GPU используется системный ``libvulkan.so``.
* Если лаунчер уже загрузил свой Vulkan и передал указатель, задайте
  ``VULKAN_PTR=<hex>`` — например, через файл ``.pojavlauncher/custom_env.txt``
  (формат ``КЛЮЧ=ЗНАЧЕНИЕ``, по одной паре на строку; PojavLauncher читает его
  перед запуском JVM). Тогда Zink не будет делать ``dlopen`` сам.

Полезные переменные окружения Zink (из документации Mesa): ``MESA_DEBUG=1``
(подробный лог), ``MESA_LOADER_DRIVER_OVERRIDE=zink`` (ставит лаунчер),
``MESA_GLSL_CACHE_DIR`` (кэш шейдеров, ставит лаунчер).

Проект
------

* Версия Mesa в основе: ``23.1.0-rc2`` (файл ``VERSION``); библиотека
  собрана с ``-Dgallium-drivers=zink``, EGL/GLX/GBM отключены.
* Лицензия — MIT, как у Mesa (``docs/license.html``).
* Файлы ``232-patch.diff``, ``log.pc``, ``nativewindow.pc``, ``sync.pc``,
  ``vulkan_android.pc``, ``vulkan_ios.pc`` — вспомогательные, оставлены из
  оригинального форка.

Документация Mesa
-----------------

* Zink: https://docs.mesa3d.org/drivers/zink.html
* Установка: https://mesa3d.org/install.html (``docs/install.rst``)
* Сборка через Meson: ``docs/meson.rst``
* Переменные окружения: ``docs/envvars.rst``
* Отчёты об ошибках: ``docs/bugs.rst``

Upstream: https://gitlab.freedesktop.org/mesa/mesa — поддержка только
по коду upstream; правки AstraGL не поддерживаются Mesa-сообществом.
