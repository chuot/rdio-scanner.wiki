```curl -sL https://rpm.nodesource.com/setup_14.x | sudo bash -```

```sudo yum upgrade -y```

```sudo yum install nodejs epel-release yum-utils -y```

```sudo yum-config-manager --enable PowerTools```

```sudo yum-config-manager --add-repo=https://negativo17.org/repos/epel-multimedia.repo```

```sudo yum install ffmpeg -y```

```sudo yum groupinstall "Development Tools" -y```

```git clone https://github.com/chuot/rdio-scanner.git```

```cd rdio-scanner```

```node run init```