# PixelDot2D-Framework-Patch-Notes

Welcome to the official release history and changelog for the **PixelDot2D Framework** (available on the [Unity Asset Store](https://assetstore.unity.com/packages/tools/utilities/pixeldot2d-framework-370674)).

For Designer workflows, architecture internals, and API references, view the [PixelDot2D Framework Documentation](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation).

## Modular Deployment & Update Lifecycle Rules

* **Assembly Definition (`.asmdef`) Isolation:** Every sub-library within the PixelDot2D ecosystem is isolated into its own explicit Assembly Definition (`.asmdef`). Framework updates are never all-or-nothing—you can selectively merge or update individual modules (`Combat`, `Modular Character`, `Items`, etc.) on your own schedule, or lock a sub-library to an older version indefinitely if it is already tightly integrated into your active project loop.

> [!IMPORTANT]
> **The Core Requirement:** While downstream sub-libraries are structurally independent of one another, the **Core** module serves as the foundational dependency for the entire ecosystem. Always ensure `Core` meets or exceeds the minimum required version of any active sub-library you update.


## Releases

  *  [Upcoming Patch Notes (v5.1.0)](PatchNotes/v5.1.0.md)
  *  [Version 5.0 (Current)](PatchNotes/v5.0.0.md)
  *  [Version 4.0](https://github.com/PixelDot2D/PixelDot2D-Core-Framework-Patch-Notes-4.0)
  *  [Pre 4.0 and below](https://github.com/PixelDot2D/PixelDot2D-Core-Framework-Patch-Notes-History-Pre-4.0)





---

## Proprietary License & Copyright Notice

Copyright © 2026–Present PixelDot2D. All Rights Reserved.

All release notes and documentation in this repository are the exclusive intellectual property of PixelDot2D. Unauthorized reproduction or redistribution is strictly prohibited.

Contact: PixelDot2D@gmail.com
