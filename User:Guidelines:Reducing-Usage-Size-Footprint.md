## Reducing Usage, Size, Footprint.

One thing in particular that I know is an issue for many people on very limited webhosting packages when it comes to implementing new software, files or scripts such as phpMussel, is limited webhosting usage capacity: So far as phpMussel is concerned, users restricted by how much space remains available on their account may wonder whether or not it's worthwhile having phpMussel hooked to their website or CMS (henceforth in this particular guide, I'll use the word "System" to refer to the CMS, script system, blog, website or other such things intended by the prospective user for phpMussel to be potentially hooked into).

As of release **v0.6i** (2015.05.22), the total size of phpMussel, uncompressed from its archive package, is **35.87MB**, and its constituent files total at **164 files** - Mightily small for something intended to deal with viruses and malware with the intensity and manner that it does, but still mightily large for many people on very limited webhosting packages. However, that said, if you happen to be one of these people, you don't necessarily -need- to upload -every- single file included in the package, and it may be possible, depending on your needs and circumstances, to significantly reduce the total size and footprint of phpMussel, without necessarily compromising on its defensive capabilities or effectiveness.

This guide is intended for those in such situations, as a way to help them with reducing the overall size and footprint of phpMussel whilst still maintaining the effectiveness of its intended use within the scope of their requirements. Taking in mind that phpMussel is built with the idea of maximum security possible without hindrance of normal System functionality, instructions within this guide, as such, are written with the intention of helping you to allow your System to operate as intended whilst still nonetheless gaining the benefits of the protections that phpMussel is intended to provide and simultaneously providing as much protection as possible wherever possible, within the scope of the capabilities of phpMussel.

If you have absolutely no problems with and no objections at all to the size and/or footprint of phpMussel, then there's very little purpose in your reading this particular guide any further, because it won't be much help to you, and therefore it's best you simply ignore it. If, however, the size or footprint of phpMussel is a problem for you, you should definitely read this guide.

Take in mind, of course, that everyone has slightly different requirements to one another, and therefore, in some situations, I may offer advice that slightly contradicts the contents of this guide.

**Question One: Do you intend to activate and use the "honeypot mode" of phpMussel?**

_A tip for those that aren't sure: If you don't know what the "honeypot mode" actually -is-, or for that matter, if you're actually unsure about this at all, then your answer is going to be "NO". Nobody should be using the honeypot mode of phpMussel unless they actually know exactly what it is, due to it having a very specific function within malware research that simply won't be useful to anyone other than those that actually know what it is and desire that specific functionality._

With that in mind; If your answer is "NO", skip the remainder of this particular question and move onto _Question Two_. If your answer is "YES", I'd suggest additionally to the above that you probably shouldn't be using the honeypot mode of phpMussel if you're having problems with the size or footprint of phpMussel, because the intended use of the honeypot mode is likely to see phpMussel accumulating additional usage of your webhosting space as time progresses that you're likely to have additional problems in the long term with, but, if you're serious about wanting to use the honeypot mode of phpMussel despite having these problems, you should probably get in touch with me directly so that I can help you in a way more specific to your particular requirements rather than rely on a standardised guide such as this one, and so, if your answer is "YES", I'd recommend not bothering any further with this guide, but instead, contact me via private message ASAP and tell me about your situation.

**Question Two: Does your System require its userbase to be able to upload any files whatsoever -other- than graphics files (images, pictures, avatars for forum accounts and etcetera)?**

If your answer to this question is "NO", then, there'll be quite a lot to phpMussel that you won't actually need for your particular system. Specifically, of that **35.87MB** I mentioned earlier in this post, **33.01MB** of it, you won't be needing. That's slightly more than **90%** of the entire phpMussel package!

If your answer to this question is "YES", skip this question and the instructions herein and move onto _Question Three_. However, if your answer to this question is "NO", please continue with this question and the instructions herein.

Step 1: Find the "only_allow_images" directive in your configuration (it should be in the "compatibility" section), and ensure that it's turned ON. It should look something like this:

	; If you only expect or only intend to allow images to be uploaded to your
	; system or CMS, and if you absolutely do not require any files other than
	; images to be uploaded to your system or CMS, this directive should be
	; enabled, but should otherwise be disabled. If this directive is enabled, it
	; will instruct phpMussel to indiscriminately block any uploads identified as
	; non-image files, without scanning them. This may reduce processing time and
	; memory usage for attempted uploads of non-image files. 0 - OFF, 1 - ON.
	only_allow_images=1

By default, it's turned OFF, so, if you need it turned ON, this -is- something that you'll need to actually do.

Step 2: Find the ASCII signatures directives in your configuration, and ensure that they're turned ON. They should look something like this:

	; Check against normalised ASCII signatures when scanning?
	; 0 = No, 1 = Yes [Default].
	ascii_clamav=1
	ascii_custom=1
	ascii_mussel=1

Step 3: Find the general signatures directives in your configuration, and ensure that they're turned ON. They should look something like this:

	; Check against general signatures when scanning? 0 = No, 1 = Yes [Default].
	general_clamav=1
	general_custom=1
	general_mussel=1

Step 4: Find the complex extended signatures directives in your configuration, and ensure that they're turned ON. They should look something like this:

	; Check against Complex Extended (CoEx) signatures when scanning?
	; 0 = No, 1 = Yes [Default].
	coex_clamav=1
	coex_custom=1
	coex_mussel=1

Step 5: Find the graphics signatures directives in your configuration, and ensure that they're turned ON. They should look something like this:

	; Check graphics files against graphics based signatures when scanning?
	; 0 = No, 1 = Yes [Default].
	graphics_clamav=1
	graphics_custom=1
	graphics_mussel=1

Step 6: By default, all chameleon detection directives should be turned ON. Ensure that this continues to be the case, because if any of them are turned OFF, you'll already be severely vulnerable to a number of threats, and more so than usual by the conclusion of the instructions of this question. Find them and ensure that they're turned ON. They should look something like this:

	; CONFIGURATION FOR SPECIFIC ATTACK DETECTIONS (NOT BASED ON CVDS)
	; Chameleon attack detection. 0 = Off, 1 = On [Default].
	; chameleon_from_php: Search for php header in files that are neither php
	; files nor recognised archives.
	chameleon_from_php=1
	; chameleon_from_exe: Search for executable headers in files that are neither
	; executables nor recognised archives and for executables whose headers are
	; incorrect.
	chameleon_from_exe=1
	; chameleon_to_archive: Search for archives whose headers are incorrect
	; (Supported: ZIP, RAR, GZ).
	chameleon_to_archive=1
	; chameleon_to_archive: Search for office documents whose headers are incorrect
	; (Supported: DOC, DOT, PPS, PPT, XLA, XLS, WIZ).
	chameleon_to_doc=1
	; chameleon_to_img: Search for images whose headers are incorrect (Supported:
	; BMP, DIB, PNG, GIF, JFI, JFIF, JIF, JP2, JPE, JPEG, JPG, XCF, PSD, PDD).
	chameleon_to_img=1
	; chameleon_to_pdf: Search for PDF files whose headers are incorrect.
	chameleon_to_pdf=1

Step 7: Find and turn OFF the following set of directives found in your configuration (as so that they look as is demonstrated below):

	; Check against MD5 signatures when scanning? 0 = No, 1 = Yes [Default].
	md5_clamav=0
	md5_custom=0
	md5_mussel=0

And:

	; Check against normalised HTML signatures when scanning?
	; 0 = No, 1 = Yes [Default].
	html_clamav=0
	html_custom=0
	html_mussel=0
	; Check PE (portable executable) sections against PE Sectional signatures when
	; scanning? 0 = No, 1 = Yes [Default].
	pe_clamav=0
	pe_custom=0
	pe_mussel=0
	; Check PE (portable executable) files (EXE, DLL, etc) against PE signatures
	; when scanning? 0 = No, 1 = Yes [Default].
	exe_clamav=0
	exe_custom=0
	exe_mussel=0
	; Check ELF files against ELF signatures when scanning?
	; 0 = No, 1 = Yes [Default].
	elf_clamav=0
	elf_custom=0
	elf_mussel=0
	; Check Mach-O files (OSX, etc) against Mach-O signatures when scanning?
	; 0 = No, 1 = Yes [Default].
	macho_clamav=0
	macho_custom=0
	macho_mussel=0
	; Check graphics files against graphics based signatures when scanning?
	; 0 = No, 1 = Yes [Default].

And:

	; Check OLE objects against OLE object signatures when scanning?
	; 0 = No, 1 = Yes [Default].
	ole_clamav=0
	ole_custom=0
	ole_mussel=0

And:

	; Check XML/XDP chunks against XML/XDP-chunk signatures when scanning?
	; 0 = No, 1 = Yes [Default].
	xmlxdp_clamav=0
	xmlxdp_custom=0
	xmlxdp_mussel=0

And:

	; Check against PDF signatures when scanning?
	; 0 = No, 1 = Yes [Default].
	pdf_clamav=0
	pdf_custom=0
	pdf_mussel=0
	; Check against Shockwave signatures when scanning?
	; 0 = No, 1 = Yes [Default].
	swf_clamav=0
	swf_custom=0
	swf_mussel=0

Save file, close.

Step 8: In the "vault" directory of your package, delete any files that have a filename beginning with "md5_*", "html_*", "pe_*", "exe_*", "elf_*", "macho_*", "ole_*", "xmlxdp_*", "pdf_*" or "swf_*".

Question two is now done! Note that all remaining questions in this guide are irrelevant at this point, as the footprint they're intended to help you free up would've already been freed up by the completion of the instructions for this particular question. You can skip the remainder of this guide.

**Question Three: Does your System require any of its userbase to be able to upload PE files?**

PE files (or "Portable Executable" files) refers to any compiled executable file intended to execute within a Windows environment or similar, and typically has a file extension such as "EXE", "DLL", "COM", "SYS" and the likes.

If your answer to this question is "YES", it's absolutely imperative for the security of your system and of your userbase that you ensure that both the "PE signatures" and the "EXE signatures" of phpMussel are existent within your installation and are functional (meaning not corrupted and with their associated directives turned ON), because these two signatures sets are specifically intended to deal with the overwhelming large number of viruses that specifically target this file format. These two signatures sets will match any PE files uploaded against known viruses intended to infect that specific file type, and considering that PE files are about the most infectable filetype that exists to-date, they're [the signature sets] very important if you're actually uploading PE files, but, they aren't really much use to you in the slightest if you're not actually needing to upload PE files. You should also note that file extensions such as "EXE" and "DLL" are included in the default filetype blacklist of the phpMussel configuration, meaning that any PE file with a natural extension will likely be blocked due to its extension being included in the filetype blacklist, and additionally, due to the defenses of phpMussel against chameleon attacks, any PE file with an unnatural extension will also likely be blocked due to those defenses, and therefore, in order to allow PE files to be uploaded without any problems, you'll need to remove those extensions from the blacklist (you should, however, in general, always leave chameleon detections turned ON).

However, if your answer to this question is "NO", because of that answer, it'll be possible for you to very quickly and easily reduce the phpMussel footprint by **23.24MB**! That's literally a reduction of _MORE THAN HALF_ of the total footprint of phpMussel! How you can do this is simple.

Step 1: Firstly, ensure that "EXE" and "DLL" exist in the filetype blacklist (found in the configuration file, "phpmussel.ini"). If you've not changed the blacklist from its default, this should already be the case and no action is required on your part for this step. This will ensure that the uploading of files with those extensions isn't permitted.

Step 2: Find the general signatures directives in your configuration, and ensure that they're turned ON. They should look something like this:

	; Check against general signatures when scanning? 0 = No, 1 = Yes [Default].
	general_clamav=1
	general_custom=1
	general_mussel=1

Step 3: Add the following signature to the "general_custom_standard.cvd" file:

	PE file:4d5a:A:2

If the only data in that file is "-EMPTY-", you can remove that line. That "-EMPTY-" is just there to prevent it from being a zero-byte file, but doesn't do anything within phpMussel at all. Also note that one line is equal to one signature within phpMussel, and therefore, unique signatures must exist one-to-a-line, without any unrelated data on that line. _Don't put multiple signatures on the same line!_

That signature is an -EXTREMELY- broad signature, intended to kill anything that includes the "magic number" for PE files. A "magic number" is a (usually) unique identifier that exists within every file of a particular filetype (most filetypes, though definitely not all, have "magic numbers") with the purpose of allowing the filetype of that file to be quickly and easily identified by the program, app or system that file is intended for. By including a signature that targets the magic number of a particular filetype, you'll essential be denying that filetype from being uploaded in any actual functional or dangerous form to your System. This also means that if you actually intend to upload that type of file to your system, you -won't- be wanting to use that particular signature.

Save file, close.

Step 4: Find the following set of directives (portable executable signatures directives) in your configuration, and turn them all OFF, so that they look like this:

	; Check PE (portable executable) sections against PE Sectional signatures when
	; scanning? 0 = No, 1 = Yes [Default].
	pe_clamav=0
	pe_custom=0
	pe_mussel=0
	; Check PE (portable executable) files (EXE, DLL, etc) against PE signatures
	; when scanning? 0 = No, 1 = Yes [Default].
	exe_clamav=0
	exe_custom=0
	exe_mussel=0

Save file, close.

Step 5: In the "vault" directory of your package, delete any files that have a filename beginning with either "pe_*" or "exe_*".

Question three is now done!

**Question Four: Does your System require its userbase to be able to upload ELF files?**

ELF files have a similar deal to PE files, but rather than being focused on Windows systems, ELF files are focused on Linux systems. It's not much, but if you don't need them, you can save **6.23KB** from the footprint. Honestly, I personally wouldn't bother about it, but, if you really want to save that extra ~6KB, the instructions of this question can help you do so. If you don't really care about the difference that ~6KB makes, you can just skip this question entirely and move straight onto _Question Five_, but if you do care about it, continue with this question for instructions on how to do so. The process for responding to this question is also similar to the process for responding to the previous question.

Similar deal to with PE files, if you want to allow ELF files to be uploaded, you'll need their signatures files to be existent, functional and non-corrupted (as in the case by default within the package), with their directives enabled (again, this is by default) and with relative filetype extensions -not- being blacklisted (in this instance, "ELF", and by default, it -is- blacklisted, so, you'll need to remove it from the blacklist to allow these such files to be uploaded), and if you -don't- want to allow ELF files to be uploaded..

Step 1: Make sure "ELF" is in the filetype blacklist (this is already the case by default).

Step 2: Find the general signatures directives in your configuration, and ensure that they're turned ON.

Step 3: Add the following signature to the "general_custom_standard.cvd" file:

	ELF file:7f454c46:A:4

Step 4: Turn OFF ELF directives ("elf_*").

Step 5: Delete vault files beginning with "elf_*".

Question four is now done!

There's also the Mach-O signatures of phpMussel (Mach-O files have a similar deal to PE files and ELF files, but rather than being focused on Windows or Linux systems, Mach-O files are focused on Apple/Mac systems), but, due to not all Mach-O files necessarily always possessing a file extension of any kind whatsoever, due to there being a number of different magic numbers that any given Mach-O file may possess and due to most of those magic numbers being common to a number of unrelated file formats, it's not quite as easy to simply cut them out from phpMussel as ELF or PE files are, so, I'm not going to write up a set of instructions concerning the Mach-O files. Like the ELF files though, they're reasonably small and shouldn't cause any hindrance to your System.

**Question Five: Does your System require use of the additional phpMussel_mail() function?**

If you don't know what that function actually -is-, then, the answer to this question will probably be "NO", because I doubt you'll be needing it anyhow if you don't know what it is. If the answer is "YES", chances are, to get this working correctly, you would've already done everything you need to do, so you can just skip this question, but, if the answer is "NO", you can save **545KB** from the footprint.

Step 1: Turn OFF mail directives ("mail_*").

Step 2: Delete vault files beginning with "mail_*".

That's it for question five.

**Question Six: Does your System require its userbase to be able to upload HTML files?**

If your answer to this question is "YES", for the security of your system and of your userbase, in addition to the "ascii", "general" and "graphics" directives that should be generally always be turned ON regardless of whether the answer to this question is YES or NO, you should also ensure that all the "html" directives (all found in the "signatures" section of your configuration) are turned ON. This should already be the case by default (but is worth double-checking if you have any doubts). Beyond that, if your answer is "YES", you can skip this question and the instructions herein and move onto _Question Seven_. However, if your answer to this question is "NO", please continue with this question and the instructions herein (you'll be able to further reduce the footprint of phpMussel by **793KB**).

Step 1: Because your answer is NO (if it's YES, you should be skipping this question), turn OFF HTML directives ("html_*").

Step 2: For added measure against the uploading of HTML files, I'd recommend the following to your filetypes blacklist: "hta,sht*,htm*,xht*,dht*,". That'll block any files that have HTML related file extensions. Additionally, if you wanted, you could also add things like "css,xml,js," to block files that aren't necessarily HTML and aren't necessarily always going to be infectable, but which may be somewhat related (actually, all three of those I cited in that example -can- be infectable, for the record, but, it probably isn't -quite- as common as it would be for HTML files to be infectable). This step isn't essential, but is probably a good idea if you're not needing to upload HTML files through your System.

Step 3: Add the following signatures to the "ascii_custom_standard.cvd" file:

	HTML file:3c21646f6374797065
	HTML file:3c626f6479
	HTML file:3c68656164
	HTML file:3c68746d6c
	HTML file:3c696672616d65
	HTML file:3c696d67
	HTML file:3c6f626a656374
	HTML file:3c736372697074
	HTML file:3c7461626c65
	HTML file:3c7469746c65

Those signatures are intended to block any files that'd otherwise normally be identified as HTML files by phpMussel, useful to block all HTML files if the uploading of HTML files isn't required but obviously problematic if the uploading of HTML is actually required.

Step 4: Delete vault files beginning with "html_*".

Question six is now done!

**Question Seven: Does your System require its userbase to be able to upload PDF files?**

Currently, the PDF signature set only occupies **1.67KB** (meaning that at this time, you wouldn't be reducing much footprint by doing away with it), but, I anticipate that footprint to significantly increase in the near future as changes and refinements are made to the signatures.

If your answer to this question is "YES", for the security of your system and of your userbase, in addition to the "ascii", "general" and "graphics" directives that should be generally always be turned ON regardless of whether the answer to this question is YES or NO, you should also ensure that all the "pdf" directives (all found in the "signatures" section of your configuration) are turned ON. This should already be the case by default (but is worth double-checking if you have any doubts). Beyond that, if your answer is "YES", you can skip this question and the instructions herein and move onto _Question Eight_. However, if your answer to this question is "NO", please continue with this question and the instructions herein.

Step 1: Turn OFF the PDF directives ("pdf_*").

Step 2: Add the following signature to the "general_custom_standard.cvd" file:

	PDF file:25504446:A:4

That signature is intended to block any files that'd otherwise normally be identified as PDF files by phpMussel (useful to block PDF files if they're undesired; don't use it if, in fact, you do wish for PDF files to be uploadable).

Step 3: Delete vault files beginning with "pdf_*".

Question seven is now done!

**Question Eight: Does your System require its userbase to be able to upload Shockwave (SWF) files?**

Currently, the SWF signature set only occupies **3.31KB** (meaning that at this time, you wouldn't be reducing much footprint by doing away with it), but, that footprint may potentially increase in the near future as changes and refinements are made to the signatures.

If your answer to this question is "YES", for the security of your system and of your userbase, in addition to the "ascii", "general" and "graphics" directives that should be generally always be turned ON regardless of whether the answer to this question is YES or NO, you should also ensure that all the "swf" directives (all found in the "signatures" section of your configuration) are turned ON. This should already be the case by default (but is worth double-checking if you have any doubts). Beyond that, if your answer is "YES", you can skip this question and the instructions herein, completing the process of working through this guide. However, if your answer to this question is "NO", please continue with this question and the instructions herein.

Step 1: Turn OFF the SWF directives ("swf_*").

Step 2: Add the following signatures to the "general_custom_standard.cvd" file:

	SWF file:435753:A:3
	SWF file:465753:A:3
	SWF file:5a5753:A:3

Those signatures are intended to block any files that'd otherwise normally be identified as shockwave files by phpMussel, useful to block all shockwave files if the uploading of shockwave files isn't required but obviously problematic if the uploading of shockwave files is actually required.

Step 3: Delete vault files beginning with "swf_*".

Question eight is now done!

**Additionally:** Remember that those files contained within the "_docs" directory of the repository and package are intended for your personal reading, that those files contained within the "_testfiles" directory of the repository and package are intended for your testing that phpMussel has been correctly installed, and that you don't need to actually upload any of those files to your webserver or website for phpMussel to correctly function! At this time, those files collectively have a footprint of **805KB**, and so, if you have actually uploaded any of those files, you could reduce your footprint by deleting them. It's also likely that your log files ("scan_log.txt" and "killed_log.txt" by default) will increase in size over time as uploads are scanned and/or blocked by phpMussel, and so, if those files start getting too large for you, you could delete them to free up any footprint that they might be imposing on your website or server.

You've now reached what is, at this present time, the end of this guide. I may modify this guide from time to time in the future if and when I can think of any ways to improve and/or if and when there are any relevant changes to phpMussel that I feel warrants the modification of this guide.

I hope this guide has been useful to you, and as usual, if you've got any further questions, comments, feedback, suggestions or the likes, feel free to share them with us. :-)

Kind Regards,
Caleb M / Maikuolan.

_Last Edited: 6th July 2015 (2015.06.06)._

_Duplicated from: <http://www.spambotsecurity.com/forum/viewtopic.php?f=59&t=3174>_

_And at: <http://sourceforge.net/p/phpmussel/discussion/documentation/thread/306aba81/?limit=25>_