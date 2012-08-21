###v1.9.1 - Aug 21 2012
- Supports the latest CryptoObfuscator build
- Fixed some Mono.Cecil antis and bugs

###v1.9.0 - Jul 24 2012
- CodeFort is now supported
- CodeWall is now supported
- ILProtector is now supported
- MPRESS is now supported
- Rummage is now supported
- Updated the Babel.NET deobfuscator code
- Updated the Crypto Obfuscator deobfuscator code
- Can now be compiled with VS2008

###v1.8.7 - Jul 20 2012
- Supports the latest MaxtoCode build
- Fixed a few bugs

###v1.8.6 - Jun 27 2012
- Supports the latest CryptoObfuscator build
- Supports the latest Agile.NET build
- Fixed a crash in Eazfuscator.NET string decrypter

###v1.8.5 - Jun 02 2012
- Supports the latest build of Agile.NET
- Fixed some Mono.Cecil antis

###v1.8.4 - May 19 2012
- Supports the latest build of Agile.NET

###v1.8.3 - May 15 2012
- Supports the latest build of Agile.NET

###v1.8.2 - May 13 2012
- Supports the latest build of CliSecure (now called Agile.NET)
- Supports older CliSecure versions (1.x-5)
- Supports the latest build of MaxtoCode
- Supports the latest build of DeepSea
- Updated Eazfuscator.NET deobfuscator
- Updated Skater.NET string decrypter

###v1.8.1 - Apr 15 2012
- Supports the latest Crypto Obfuscator build

###v1.8.0 - Apr 15 2012
- Supports CliSecure 6.0
	- Devirtualizes CSVM code
	- Dynamic decryption of methods encrypted with the new encryption algorithm
- Supports the latest Eazfuscator.NET build
- Supports the latest Crypto Obfuscator build
- MaxtoCode
	- Supports the latest build
	- Decrypts encrypted strings
	- Better MC detection
- Updated Skater.NET string decrypter

###v1.7.4 - Mar 23 2012
- Supports the latest Eazfuscator.NET version (3.3.143)
- Supports Compact Framework assemblies obfuscated with Eazfuscator.NET
- Supports Silverlight assemblies obfuscated with Eazfuscator.NET
- Supports Silverlight assemblies obfuscated with DeepSea
- Restores resource names ending in ".g.resources" (Spices.Net)
- Some WinForm property names weren't restored. Now they are.
- Added some more assembly search paths.

###v1.7.3 - Mar 15 2012
- Added support for latest Crypto Obfuscator 2012 version
- Added support for latest DeepSea 4.0.4 version
- Added support for latest Eazfuscator.NET version (3.3.136)

###v1.7.2 - Mar 11 2012
- Added support for a new Eazfuscator 3.3 version (3.3.134) released 1-2 days ago
- Updated detection of SA v2 string decrypter

###v1.7.1 - Mar 08 2012
- Added support for latest Eazfuscator.NET (3.3.128)
- MaxtoCode name regex was updated
- Fixed two renamer bugs

###v1.7.0 - Mar 01 2012
- MaxtoCode is now supported
- Full Eazfuscator.NET support (static decryption of strings, assemblies, resources)
- Added CF 2.0 and 3.5 assembly search paths

###v1.6.1 - Feb 23 2012
- N00b proofed de4dot.exe: pause before exiting if started from explorer.exe
- Fixed a bug (Issue #24)

###v1.6.0 - Feb 12 2012
- Added CodeVeil support (v3.2 - v5.0)
- Added Spices.Net support
- Fixed Mono.Cecil crash when methods contained encrypted instructions

###v1.5.1 - Feb 01 2012

- BUGFIX: Fixed a crash when deobfuscating some SA obfuscated files

###v1.5.0 - Jan 29 2012

- Deobfuscating files is now 7-30% faster
- Added support for Babel .NET
- Added support for DeepSea
- Added support for Goliath .NET
- Added support for Skater .NET