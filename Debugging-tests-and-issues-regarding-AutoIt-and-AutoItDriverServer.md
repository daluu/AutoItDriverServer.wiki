Issues you encounter may be specific to AutoItDriverServer or equally likely AutoIt/AutoItX itself.

If you find something that doesn't work with the server that doesn't appear straightforward as server specific, you can try debugging your test in native AutoIt APIs first to narrow down and/or confirm the problem. If it doesn't work via AutoIt/AutoItX, then the problem is not with the server.

As there are multiple ways to use and debug with AutoIt/AutoItX, I won't list examples and info here. You can do your research online for example code, etc. or try the AutoIt support forum, particularly the [[AutoIt ActiveX/COM help forum|http://www.autoitscript.com/forum/forum/14-activexcom-help-and-support-autoitx/]].

There are 2 options in general for debugging AutoIt, depending on your preference:

* write the AutoIt code in native AutoIt script language then run it via AutoIt or compile to executable to run/deploy anywhere

* write as AutoItX COM (or less likely C/C++ DLL) API calls using your preferred programming language (Java, .NET, Python, Ruby, node.js, Perl, PHP, VBScript, etc.). If you ask me personally, when debugging or testing this route, I prefer VBScript since it's available on all Windows computers without any extra installation or setup (.NET COM interop, .NET reg free COM, Java COM bindings, installing Java/.NET/Python/Ruby/etc.)