# Source File Header Template

Every source file in this repository must carry a copyright and license
header. Use the appropriate template below for the file type.

The SPDX-License-Identifier line is mandatory; it is what license-scanning
tools (FOSSA, Black Duck, Snyk, ScanCode, REUSE) use to classify the
file. Do not omit it.

--------------------------------------------------------------------------------
For C, C++, Go, Rust, and other C-family source files:
--------------------------------------------------------------------------------

// SPDX-License-Identifier: MIT
//
// Copyright (C) 2026 Amken LLC <https://www.amken.us>
//
// This file is part of the ticktrace Assembly SDK.
//
// Licensed under the MIT License. See LICENSE in the root of this repository.

--------------------------------------------------------------------------------
For assembly source files (.S, .s):
--------------------------------------------------------------------------------

// SPDX-License-Identifier: MIT
//
// Copyright (C) 2026 Amken LLC <https://www.amken.us>
//
// This file is part of the ticktrace Assembly SDK.
// Licensed under the MIT License. See LICENSE in the root of this repository.

(Use `@` or `;` for the comment prefix instead of `//` if your assembler
requires it. GNU as on Arm accepts both `//` and `@` for line comments.)

--------------------------------------------------------------------------------
For Python, shell, YAML, CMake, Makefiles, and other #-comment files:
--------------------------------------------------------------------------------

# SPDX-License-Identifier: MIT
#
# Copyright (C) 2026 Amken LLC <https://www.amken.us>
#
# This file is part of the ticktrace Assembly SDK.
# Licensed under the MIT License. See LICENSE in the root of this repository.

--------------------------------------------------------------------------------
Short-form header (acceptable for small files, examples, and tests):
--------------------------------------------------------------------------------

// SPDX-License-Identifier: MIT
// Copyright (C) 2026 Amken LLC. See LICENSE.

--------------------------------------------------------------------------------
Notes
--------------------------------------------------------------------------------

1. The copyright year should be the year of first publication of the
   file, NOT the year of the most recent edit. Do not "update" the year
   on every commit.

2. When merging substantive third-party contributions, add the
   contributor's copyright line BELOW Amken's.

3. Do not modify the SPDX identifier. License scanners parse "MIT"
   literally.

4. The REUSE specification (https://reuse.software/) is the
   authoritative reference for SPDX header usage in source files.
   This repository aims to be REUSE-compliant.
