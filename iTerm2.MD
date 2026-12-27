# iTerm2 설치

```sh
H="iterm2"; D="com"; curl -fL "https://${H}.${D}/downloads/stable/latest" -o ~/Downloads/iterm2.zip && unzip -q ~/Downloads/iterm2.zip -d /Applications/ && rm ~/Downloads/iterm2.zip
```

기본적인거 설치하기

- OH MY SZH 설치
```sh
H="raw.githubusercontent"; D="com"; P="ohmyzsh/ohmyzsh/master/tools/install.sh"; sh -c "$(curl -fsSL "https://${H}.${D}/${P}")"
```

- HomeBrew 설치
  - 인텔 맥 : 개발종료 되어서 터미널에서 설치 불가능. MacPort 를 설치하라고 하는데 별루다.
    - [6.0.22 버전 설치 - 소노마에서도 사용가능](https://github.com/Homebrew/brew/releases/tag/6.0.22)
  - Apple Silicon processors
  
  ```sh
  /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
  ```

  - 환경 변수(PATH) 설정: 설치가 끝난 뒤 터미널에 뜨는 Next steps 안내 명령어를 실행합니다. 애플 실리콘(M1~M4 등) Mac에서 zsh: command not found: brew가 뜨면 아래처럼 설정할 수 있습니다.
  ```bash
    echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
    eval "$(/opt/homebrew/bin/brew shellenv)"
  ```

  <br>

  - [인텍 맥용 Home Brew 설치 참조](HomeBrew.md)
  
- Home Brew 로 git 을 설치
  ```sh
  brew install git
  ```
  - 안될 경우 패키지를 다운받아서 설치 : [git 패키지 다운로드](https://sourceforge.net/projects/git-osx-installer/files/)
