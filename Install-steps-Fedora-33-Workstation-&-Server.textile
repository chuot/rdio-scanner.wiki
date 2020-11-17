curl -sL https://rpm.nodesource.com/setup_14.x | bash -
yum upgrade -y
yum install https://download1.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm -y
yum install nodejs ffmpeg -y
yum groupinstall "Development Tools" -y
git clone https://github.com/chuot/rdio-scanner.git
cd rdio-scanner
node run init