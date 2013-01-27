### Supported Platforms

Dart has been tested to run with Mountain Lion 10.8 with CLang 

### Installation with Homebrew

Install homebrew (http://mxcl.github.com/homebrew/) using 

    ruby -e "$(curl -fsSkL raw.github.com/mxcl/homebrew/go)"

You will need basic packages like git and cmake

    brew install git
    brew install cmake
    brew install flann
    brew install boost
    brew install eigen

The rest of the dependencies can be used with these scripts

    brew install http://dart.golems.org/downloads/brew/tinyxml.rb
    brew install http://dart.golems.org/downloads/brew/tinyxml2.rb
    brew install http://dart.golems.org/downloads/brew/assimp3.rb
    brew install http://dart.golems.org/downloads/brew/libccd.rb
    brew install http://dart.golems.org/downloads/brew/fcl.rb
    brew install http://dart.golems.org/downloads/brew/gtest.rb

After this you should be able to clone the dart repository (branch: robotics) and compile it.