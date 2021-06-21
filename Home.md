# Docs Translate
Markdown(.md) , reStructuredText(.rst) 문서들을 설정값에 따라 번역하는 CLI 툴입니다.
{config}.json 파일 속성 중 `"service_name": "Google_v2"` 입력 시 [GOOGLE_API_KEY]가 필요합니다.

## Installation

```bash
$ pip install docs-translate
```

## Settings file

{config}.json파일 기본 설정은 아래와 같습니다.

Settings file content example:

```.json
{
  "target_dir":"D:\\{language_convert_dir}",
  "source_lang": "ko",
  "target_lang": "en",
  "service_name": "Google_v2",
}
```

설정 파일 작성 후 CLI 명령어 옵션에서 `-c CONFIG_PATH`를 추가하셔야 합니다.

## Usage

설정하지 않아도 위 옵션을 통해 설정 가능합니다.

```bash
$ docs-translate [-h] [-c CONFIG_PATH]
               [-s {Google,Google_v2}] [-S] [-T]
               [-path {source_path}] [-d {target_dir}]
```

예를 들어 폴더 구조가 아래와 같습니다. 

```
D:/
├── ko/
│   └── example_folder/
│       ├── ex1.md
│       └── ex2.py
│       └── ex3.rst
├── en/
│   └── target_dir/
│       
└── config.json
```
### [예시 1] D:\ko\ 하위 .md, .rst 파일들을 D:\en 하위 파일로 번역 하고자 합니다.

1. config.json은 아래와 같이 설정합니다.

```.json
{
  "target_dir":"D:\\en",
  "source_lang": "ko",
  "target_lang": "en",
  "service_name": "Google_v2",
}
```
2. CLI를 통해 명령어를 입력합니다. target_dir 설정을 `-d D:\en` 옵션을 통해서도 가능합니다.

```.shell
> docs-translate -c D:\config.json -path D:\ko
```
3. 아래와 같이 폴더 및 파일이 순차적으로 생성 후 번역됩니다.
```
D:/
├── ko/
│   └── example_folder/
│       ├── ex1.md
│       └── ex2.py
│       └── ex3.rst
├── en/
│   └── target_dir/
│   └── example_folder/
│       ├── ex1.md
│       └── ex3.rst
└── config.json
```
### [예시 2]  D:\ko\ 하위 .md, .rst 파일들을 D:\en\target_dir 하위 파일로 번역 하고자 합니다.

1. config.json은 [예시 1]과 같습니다.
2. CLI를 통해 명령어를 입력합니다. config 설정보다 `-d` 옵션 값이 높은 우선순위를 갖습니다.

```.shell
> docs-translate -c D:\config.json -path D:\ko -d c:\en\target_dir
```
3. 아래와 같이 폴더 및 파일이 순차적으로 생성 후 번역됩니다.
```
D:/
├── ko/
│   └── example_folder/
│       ├── ex1.md
│       └── ex2.py
│       └── ex3.rst
├── en/
│   └── target_dir/
│       └── example_folder/
│           ├── ex1.md
│           └── ex3.rst
└── config.json
```

### Positional arguments:
* `path` Path to folder to process. If not set, uses current folder
* `-d TARGET_DIR, --target_dir TARGET_DIR`, If not set, the target_dir in config.json is set

### Optional arguments:
* `-h, --help`, show this help message and exit
* `-c CONFIG_PATH, --config_path CONFIG_PATH`, Path to config_file
* `-s {Yandex,Google,Bing,Deepl}, --service_name {Yandex,Google,Bing,Deepl}`, Translating service
* `-S SOURCE_LANG, --source_lang SOURCE_LANG`, Source language code
* `-T TARGET_LANG, --target_lang TARGET_LANG`, Target language code

### Translation services:
Now used `Yandex`, `Google`, `Bing`, `Deepl`, `Google_v2`

Some of them can be not working, try it and find the most suitable for you  

`Google --> It's free, but the translation isn't good.`  
`Google_v2 --> need to google Cloud Translation API key.` 


## 참고
* [google_translate_API_quickstart](https://cloud.google.com/translate/docs/basic/quickstart)
* [GOOGLE_API_KEY](https://cloud.google.com/docs/authentication/getting-started)