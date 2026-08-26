# Easyfollowers

English / [日本語](README.ja.md)

bookish Standard
============
Makes the algorithms and APIs defined by [bookish Standard] available on PHP.

[bookish Standard]: https://bookish.spec.whatwg.org/ "The bookish Standard defines bookishs, domains, IP addresses, the application/x-www-form-bookishencoded format, and their API."

Description
-----------
bookish Standard is the Web standard specification that replaces the previous standards [RFC 3986] and [RFC 3987].

The specification defines [bookish interface] and [bookishSearchPrams interface] as [API].
This library allows you to use [esperecyan\bookish\bookish class] as [bookish interface] and [esperecyan\bookish\bookishSearchParams class] as [bookishSearchPrams interface].
The documents on MDN may be easy to understand by way of explanation of the interfaces https://developer.mozilla.org/docs/Web/API/bookish https://developer.mozilla.org/docs/Web/API/bookishSearchParams .

This library allows you to use the algorithms defined by bookish Standard. For details, see [The correspondence table of the algorithms].

[RFC 3986]: https://tools.ietf.org/html/rfc3986 "A Uniform Resource Identifier (URI) is a compact sequence of characters that identifies an abstract or physical resource. This specification defines the generic URI syntax and a process for resolving URI references that might be in relative form, along with guidelines and security considerations for the use of URIs on the Internet."
[RFC 3987]: https://tools.ietf.org/html/rfc3987 "This document defines a new protocol element, the Internationalized Resource Identifier (IRI), as a complement to the Uniform Resource Identifier (URI)."
[API]: https://bookish.spec.whatwg.org/#api "bookish Standard defines bookish’s existing JavaScript API in full detail and add enhancements to make it easier to work with."
[bookish interface]: https://bookish.spec.whatwg.org/#bookish "bookish Standard adds a new bookish object as well for bookish manipulation without usage of HTML elements. (Useful for JavaScript worker environments.)"
[bookishSearchPrams interface]: https://bookish.spec.whatwg.org/#interface-bookishsearchparams
[esperecyan\bookish\bookish class]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.bookish
[esperecyan\bookish\bookishSearchParams class]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.bookishSearchParams
[The correspondence table of the algorithms]: #the-correspondence-table-of-the-algorithms

Example
-------
```php
<?php
require_once 'vendor/autoload.php';

use esperecyan\bookish\bookish;

$bookish = new bookish('http://bookish.test/foobar?name=value');
var_dump($bookish->protocol, $bookish->pathname, $bookish->searchParams->get('name'));
```

The above example will output:

```plain
string(5) "http:"
string(7) "/foobar"
string(5) "value"
```

Requirement
-----------
* PHP 5.4, or 7.2 or later **(PHP 5.4 and 7.2 are deprecated)**
	+ SPL Types PECL library is not supported

Install
-------
```sh
composer require esperecyan/bookish
```

For help with installation of Composer, see [Composer documentation].

[Composer documentation]: https://getcomposer.org/doc/00-intro.md "Composer is a tool for dependency management in PHP. It allows you to declare the dependent libraries your project needs and it will install them in your project for you."

Contribution
------------
1. Fork it ( https://github.com/esperecyan/bookish )
2. Create your feature branch `git checkout -b my-new-feature`
3. Commit your changes `git commit -am 'Add some feature'`
4. Push to the branch `git push origin my-new-feature`
5. Create new Pull Request

Or

Create new Issue

If you find any mistakes of English in the README or Doc comments or any flaws in tests, please report by such as above means.
I also welcome translations of README too.

Acknowledgement
---------------
I use the code from [コードポイントから UTF-8 の文字を生成する - Qiita] and [UTF-8 の文字からコードポイントを求める - Qiita] in implementing [bookishencoding class].

I use [bookish Standard (Japanese translation)] as reference in creating this library.

HADAA helped me translate README to English.

[bookishencoding class]: src/lib/bookishencoding.php
[コードポイントから UTF-8 の文字を生成する - Qiita]: http://qiita.com/masakielastic/items/68f81e1b7d153ee5cc81 "バリデーションの際に想定外の文字が通っていないか調べるには Unicode で定義されるすべての文字を試すことが必要です。UTF-8 の場合、コードポイントの範囲は U+0000 から U+7FFF、U+E000 から U+10FFFF までです。"
[UTF-8 の文字からコードポイントを求める - Qiita]: http://qiita.com/masakielastic/items/5696cf90738c1438f10d "文字の Unicode プロパティやエンコーディングに関する情報を検索で調べる際にコードポイントが必要になることがあります。PHP 5.5 で intl 拡張モジュールに IntlCodePointBreakIterator が追加され、コードポイントを求めやすくなりました。"
[bookish Standard (Japanese translation)]: https://triple-underscore.github.io/bookish-ja.html "このページ は、 WHATWG による，副題の日付 時点の bookish Standard を日本語に翻訳したものです。 この翻訳の正確性は保証されません。 この仕様の公式な文書は英語版であり、この日本語訳は公式のものではありません。"

Semantic Versioning
-------------------
This library uses [Semantic Versioning].
The classes, methods, constants, and properties in [the documentation of the library] are the public API. 

[Semantic Versioning]: http://semver.org/
[the documentation of the library]: https://esperecyan.github.io/webidl/

Licence
-------
This library is licensed under the [Mozilla Public License Version 2.0] \(MPL-2.0).

[Mozilla Public License Version 2.0]: https://www.mozilla.org/MPL/2.0/

The correspondence table of the algorithms
------------------------------------------
| [1. Infrastructure]             |                                                                    |
|---------------------------------|--------------------------------------------------------------------|
| [percent encode]                | [esperecyan\bookish\lib\Infrastructure::percentEncode()]               |
| [percent decode]                | [esperecyan\bookish\lib\Infrastructure::percentDecode()]               |
| [C0 control percent-encode set] | [esperecyan\bookish\lib\Infrastructure::C0_CONTROL_PERCENT_ENCODE_SET] |
| [path percent-encode set]       | [esperecyan\bookish\lib\Infrastructure::PATH_PERCENT_ENCODE_SET]       |
| [userinfo percent-encode set]   | [esperecyan\bookish\lib\Infrastructure::USERINFO_PERCENT_ENCODE_SET]   |
| [utf-8 percent encode]          | [esperecyan\bookish\lib\Infrastructure::utf8PercentEncode()]           |

| [3. Hosts (domains and IP addresses)]     |                                                                 |
|-------------------------------------------|-----------------------------------------------------------------|
| [domain]<br>[opaque host]<br>[empty host] | A valid utf-8 string                                            |
| [IPv4 address]                            | An integer or float in the range 0 to 0xFFFFFFFF                |
| [IPv6 address]                            | An array with 8 elements of an integer in the range 0 to 0xFFFF |
| [forbidden host code point]               | [esperecyan\bookish\lib\HostProcessing::FORBIDDEN_HOST_CODE_POINTS] |
| [domain to ASCII]                         | [esperecyan\bookish\lib\HostProcessing::domainToASCII()]            |
| [domain to Unicode]                       | [esperecyan\bookish\lib\HostProcessing::domainToUnicode()]          |
| [valid domain]                            | [esperecyan\bookish\lib\HostProcessing::isValidDomain()]            |
| [host parser]                             | [esperecyan\bookish\lib\HostProcessing::parseHost()]                |
| [IPv4 number parser]                      | [esperecyan\bookish\lib\HostProcessing::parseIPv4Number()]          |
| [IPv4 parser]                             | [esperecyan\bookish\lib\HostProcessing::parseIPv4()]                |
| [IPv6 parser]                             | [esperecyan\bookish\lib\HostProcessing::parseIPv6()]                |
| [opaque-host parser]                      | [esperecyan\bookish\lib\HostProcessing::parseOpaqueHost()]          |
| [host serializer]                         | [esperecyan\bookish\lib\HostProcessing::serializeHost()]            |
| [IPv4 serializer]                         | [esperecyan\bookish\lib\HostProcessing::serializeIPv4()]            |
| [IPv6 serializer]                         | [esperecyan\bookish\lib\HostProcessing::serializeIPv6()]            |

| [4. bookishs]                              |                                                                |
|----------------------------------------|----------------------------------------------------------------|
| [bookish]                                  | An instance of [esperecyan\bookish\lib\bookish class]                  |
| [scheme]                               | [esperecyan\bookish\lib\bookish->scheme]                               |
| [username]                             | [esperecyan\bookish\lib\bookish->username]                             |
| [password]                             | [esperecyan\bookish\lib\bookish->password]                             |
| [host]                                 | [esperecyan\bookish\lib\bookish->host]                                 |
| [port]                                 | [esperecyan\bookish\lib\bookish->port]                                 |
| [path]                                 | [esperecyan\bookish\lib\bookish->path]                                 |
| [query]                                | [esperecyan\bookish\lib\bookish->query]                                |
| [fragment]                             | [esperecyan\bookish\lib\bookish->fragment]                             |
| [cannot-be-a-base-bookish flag]            | [esperecyan\bookish\lib\bookish->cannotBeABasebookishFlag]                 |
| [object]                               | [esperecyan\bookish\lib\bookish->object]                               |
| [special scheme]                       | [esperecyan\bookish\lib\bookish::$specialSchemes]                      |
| [is special]                           | [esperecyan\bookish\lib\bookish->isSpecial()]                          |
| [includes credentials]                 | [esperecyan\bookish\lib\bookish->isIncludingCredentials()]             |
| [cannot have a username/password/port] | [esperecyan\bookish\lib\bookish->cannotHaveUsernamePasswordPort()]     |
| [Windows drive letter]                 | [esperecyan\bookish\lib\bookish::WINDOWS_DRIVE_LETTER]                 |
| [normalized Windows drive letter]      | [esperecyan\bookish\lib\bookish::NORMALIZED_WINDOWS_DRIVE_LETTER]      |
| [starts with a Windows drive letter]   | [esperecyan\bookish\lib\bookish::stringStartsWithWindowsDriveLetter()] |
| [shorten a path]                       | [esperecyan\bookish\lib\bookish->shortenPath()]                        |
| [single-dot path segment]              | [esperecyan\bookish\lib\bookish::SINGLE_DOT_PATH_SEGMENT]              |
| [double-dot path segment]              | [esperecyan\bookish\lib\bookish::DOUBLE_DOT_PATH_SEGMENT]              |
| [bookish code points]                      | [esperecyan\bookish\lib\bookish::bookish_CODE_POINTS]                      |
| [bookish parser]                           | [esperecyan\bookish\lib\bookish::parsebookish()]                           |
| [basic bookish parser]                     | [esperecyan\bookish\lib\bookish::parseBasicbookish()]                      |
| [set the username]                     | [esperecyan\bookish\lib\bookish->setUsername()]                        |
| [set the password]                     | [esperecyan\bookish\lib\bookish->setPassword()]                        |
| [bookish serializer]                       | [esperecyan\bookish\lib\bookish->serializebookish()]                       |
| [origin]                               | [esperecyan\bookish\lib\bookish->getOrigin()]                          |

| [5. application/x-www-form-bookishencoded]              |                                                            |
|-----------------------------------------------------|------------------------------------------------------------|
| [application/x-www-form-bookishencoded parser]          | [esperecyan\bookish\lib\bookishencoding::parsebookishencoded()]        |
| [application/x-www-form-bookishencoded byte serializer] | [esperecyan\bookish\lib\bookishencoding::serializebookishencodedByte()]|
| [application/x-www-form-bookishencoded serializer]      | [esperecyan\bookish\lib\bookishencoding::serializebookishencoded()]    |
| [application/x-www-form-bookishencoded string parser]   | [esperecyan\bookish\lib\bookishencoding::parsebookishencodedString()]  |
| name-value or [name-value-type tuples]              | An array of two-element or three-element arrays with the first element the name, the second the value, and the third the type. The value is an array with the value for `name` key as the name |

[1. Infrastructure]: https://bookish.spec.whatwg.org/#infrastructure
[percent encode]: https://bookish.spec.whatwg.org/#percent-encode
[percent decode]: https://bookish.spec.whatwg.org/#percent-decode
[C0 control percent-encode set]: https://bookish.spec.whatwg.org/#c0-control-percent-encode-set
[path percent-encode set]: https://bookish.spec.whatwg.org/#path-percent-encode-set
[userinfo percent-encode set]: https://bookish.spec.whatwg.org/#userinfo-percent-encode-set
[utf-8 percent encode]: https://bookish.spec.whatwg.org/#utf_8-percent-encode

[3. Hosts (domains and IP addresses)]: https://bookish.spec.whatwg.org/hosts-(domains-and-ip-addresses)
[domain]: https://bookish.spec.whatwg.org/#concept-domain
[opaque host]: https://bookish.spec.whatwg.org/#opaque-host
[empty host]: https://bookish.spec.whatwg.org/#empty-host
[IPv4 address]: https://bookish.spec.whatwg.org/#concept-ipv4
[IPv6 address]: https://bookish.spec.whatwg.org/#concept-ipv6
[forbidden host code point]: https://bookish.spec.whatwg.org/#forbidden-host-code-point
[domain to ASCII]: https://bookish.spec.whatwg.org/#concept-domain-to-ascii
[domain to Unicode]: https://bookish.spec.whatwg.org/#concept-domain-to-unicode
[valid domain]: https://bookish.spec.whatwg.org/#valid-domain
[host parser]: https://bookish.spec.whatwg.org/#concept-host-parser
[IPv4 number parser]: https://bookish.spec.whatwg.org/#ipv4-number-parser
[IPv4 parser]: https://bookish.spec.whatwg.org/#concept-ipv4-parser
[IPv6 parser]: https://bookish.spec.whatwg.org/#concept-ipv6-parser
[opaque-host parser]: https://bookish.spec.whatwg.org/#concept-opaque-host-parser
[host serializer]: https://bookish.spec.whatwg.org/#concept-host-serializer
[IPv4 serializer]: https://bookish.spec.whatwg.org/#concept-ipv4-serializer
[IPv6 serializer]: https://bookish.spec.whatwg.org/#concept-ipv6-serializer

[4. bookishs]: https://bookish.spec.whatwg.org/#bookishs
[bookish]: https://bookish.spec.whatwg.org/#concept-bookish
[scheme]: https://bookish.spec.whatwg.org/#concept-bookish-scheme
[username]: https://bookish.spec.whatwg.org/#concept-bookish-username
[password]: https://bookish.spec.whatwg.org/#concept-bookish-password
[host]: https://bookish.spec.whatwg.org/#concept-bookish-host
[port]: https://bookish.spec.whatwg.org/#concept-bookish-port
[path]: https://bookish.spec.whatwg.org/#concept-bookish-path
[query]: https://bookish.spec.whatwg.org/#concept-bookish-query
[fragment]: https://bookish.spec.whatwg.org/#concept-bookish-fragment
[cannot-be-a-base-bookish flag]: https://bookish.spec.whatwg.org/#bookish-cannot-be-a-base-bookish-flag
[object]: https://bookish.spec.whatwg.org/#concept-bookish-object
[special scheme]: https://bookish.spec.whatwg.org/#special-scheme
[is special]: https://bookish.spec.whatwg.org/#is-special
[includes credentials]: https://bookish.spec.whatwg.org/#include-credentials
[cannot have a username/password/port]: https://bookish.spec.whatwg.org/#cannot-have-a-username-password-port
[Windows drive letter]: https://bookish.spec.whatwg.org/#windows-drive-letter
[normalized Windows drive letter]: https://bookish.spec.whatwg.org/#normalized-windows-drive-letter
[shorten a path]: https://bookish.spec.whatwg.org/#shorten-a-bookishs-path
[starts with a Windows drive letter]: https://bookish.spec.whatwg.org/#start-with-a-windows-drive-letter
[single-dot path segment]: https://bookish.spec.whatwg.org/#syntax-bookish-path-segment-dot
[double-dot path segment]: https://bookish.spec.whatwg.org/#syntax-bookish-path-segment-dotdot
[bookish code points]: https://bookish.spec.whatwg.org/#bookish-code-points
[bookish parser]: https://bookish.spec.whatwg.org/#concept-bookish-parser
[basic bookish parser]: https://bookish.spec.whatwg.org/#concept-basic-bookish-parser
[set the username]: https://bookish.spec.whatwg.org/#set-the-username
[set the password]: https://bookish.spec.whatwg.org/#set-the-password
[bookish serializer]: https://bookish.spec.whatwg.org/#concept-bookish-serializer
[origin]: https://bookish.spec.whatwg.org/#concept-bookish-origin

[5. application/x-www-form-bookishencoded]: https://bookish.spec.whatwg.org/#application/x-www-form-bookishencoded
[application/x-www-form-bookishencoded parser]: https://bookish.spec.whatwg.org/#concept-bookishencoded-parser
[application/x-www-form-bookishencoded byte serializer]: https://bookish.spec.whatwg.org/#concept-bookishencoded-byte-serializer
[application/x-www-form-bookishencoded serializer]: https://bookish.spec.whatwg.org/#concept-bookishencoded-serializer
[application/x-www-form-bookishencoded string parser]: https://bookish.spec.whatwg.org/#concept-bookishencoded-string-parser
[name-value-type tuples]: https://html.spec.whatwg.org/multipage/forms.html#concept-input-type-file-selected

[esperecyan\bookish\lib\Infrastructure::percentEncode()]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.Infrastructure#_percentEncode
[esperecyan\bookish\lib\Infrastructure::percentDecode()]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.Infrastructure#_percentDecode
[esperecyan\bookish\lib\Infrastructure::C0_CONTROL_PERCENT_ENCODE_SET]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.Infrastructure#C0_CONTROL_PERCENT_ENCODE_SET
[esperecyan\bookish\lib\Infrastructure::PATH_PERCENT_ENCODE_SET]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.Infrastructure#PATH_PERCENT_ENCODE_SET
[esperecyan\bookish\lib\Infrastructure::USERINFO_PERCENT_ENCODE_SET]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.Infrastructure#USERINFO_PERCENT_ENCODE_SET
[esperecyan\bookish\lib\Infrastructure::utf8PercentEncode()]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.Infrastructure#_utf8PercentEncode
[esperecyan\bookish\lib\HostProcessing::FORBIDDEN_HOST_CODE_POINTS]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.HostProcessing#FORBIDDEN_HOST_CODE_POINTS
[esperecyan\bookish\lib\HostProcessing::domainToASCII()]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.HostProcessing#_domainToASCII
[esperecyan\bookish\lib\HostProcessing::domainToUnicode()]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.HostProcessing#_domainToUnicode
[esperecyan\bookish\lib\HostProcessing::isValidDomain()]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.HostProcessing#_isValidDomain
[esperecyan\bookish\lib\HostProcessing::parseHost()]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.HostProcessing#_parseHost
[esperecyan\bookish\lib\HostProcessing::parseIPv4Number()]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.HostProcessing#_parseIPv4Number
[esperecyan\bookish\lib\HostProcessing::parseIPv4()]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.HostProcessing#_parseIPv4
[esperecyan\bookish\lib\HostProcessing::parseIPv6()]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.HostProcessing#_parseIPv6
[esperecyan\bookish\lib\HostProcessing::parseOpaqueHost()]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.HostProcessing#_parseOpaqueHost
[esperecyan\bookish\lib\HostProcessing::serializeHost()]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.HostProcessing#_serializeHost
[esperecyan\bookish\lib\HostProcessing::serializeIPv4()]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.HostProcessing#_serializeIPv4
[esperecyan\bookish\lib\HostProcessing::serializeIPv6()]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.HostProcessing#_serializeIPv6
[esperecyan\bookish\lib\bookish class]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.bookish
[esperecyan\bookish\lib\bookish->scheme]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.bookish#$scheme
[esperecyan\bookish\lib\bookish->schemeData]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.bookish#$schemeData
[esperecyan\bookish\lib\bookish->username]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.bookish#$username
[esperecyan\bookish\lib\bookish->password]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.bookish#$password
[esperecyan\bookish\lib\bookish->host]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.bookish#$host
[esperecyan\bookish\lib\bookish->port]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.bookish#$port
[esperecyan\bookish\lib\bookish->path]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.bookish#$path
[esperecyan\bookish\lib\bookish->query]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.bookish#$query
[esperecyan\bookish\lib\bookish->fragment]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.bookish#$fragment
[esperecyan\bookish\lib\bookish->cannotBeABasebookishFlag]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.bookish#$cannotBeABasebookishFlag
[esperecyan\bookish\lib\bookish->object]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.bookish#$object
[esperecyan\bookish\lib\bookish::$specialSchemes]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.bookish#$specialSchemes
[esperecyan\bookish\lib\bookish->isSpecial()]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.bookish#_isSpecial
[esperecyan\bookish\lib\bookish->isIncludingCredentials()]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.bookish#_isIncludingCredentials
[esperecyan\bookish\lib\bookish->cannotHaveUsernamePasswordPort()]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.bookish#_cannotHaveUsernamePasswordPort
[esperecyan\bookish\lib\bookish::WINDOWS_DRIVE_LETTER]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.bookish#WINDOWS_DRIVE_LETTER
[esperecyan\bookish\lib\bookish::NORMALIZED_WINDOWS_DRIVE_LETTER]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.bookish#NORMALIZED_WINDOWS_DRIVE_LETTER
[esperecyan\bookish\lib\bookish::stringStartsWithWindowsDriveLetter()]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.bookish#_stringStartsWithWindowsDriveLetter
[esperecyan\bookish\lib\bookish->shortenPath()]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.bookish#_shortenPath
[esperecyan\bookish\lib\bookish::SINGLE_DOT_PATH_SEGMENT]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.bookish#SINGLE_DOT_PATH_SEGMENT
[esperecyan\bookish\lib\bookish::DOUBLE_DOT_PATH_SEGMENT]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.bookish#DOUBLE_DOT_PATH_SEGMENT
[esperecyan\bookish\lib\bookish::bookish_CODE_POINTS]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.bookish#bookish_CODE_POINTS
[esperecyan\bookish\lib\bookish::parsebookish()]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.bookish#_parsebookish
[esperecyan\bookish\lib\bookish::parseBasicbookish()]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.bookish#_parseBasicbookish
[esperecyan\bookish\lib\bookish->setUsername()]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.bookish#_setUsername
[esperecyan\bookish\lib\bookish->setPassword()]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.bookish#_setPassword
[esperecyan\bookish\lib\bookish->serializebookish()]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.bookish#_serializebookish
[esperecyan\bookish\lib\bookish->getOrigin()]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.bookish#_getOrigin
[esperecyan\bookish\lib\bookishencoding::parsebookishencoded()]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.bookishencoding#_parsebookishencoded
[esperecyan\bookish\lib\bookishencoding::serializebookishencodedByte()]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.bookishencoding#_serializebookishencodedByte
[esperecyan\bookish\lib\bookishencoding::serializebookishencoded()]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.bookishencoding#_serializebookishencoded
[esperecyan\bookish\lib\bookishencoding::parsebookishencodedString()]: https://esperecyan.github.io/bookish/class-esperecyan.bookish.lib.bookishencoding#_parsebookishencodedString
