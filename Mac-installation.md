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

    brew install https://raw.github.com/golems/homebrew/master/Library/Formula/tinyxml.rb
    brew install https://raw.github.com/golems/homebrew/master/Library/Formula/tinyxml2.rb
    brew install https://raw.github.com/golems/homebrew/master/Library/Formula/libccd.rb
    brew install https://raw.github.com/golems/homebrew/master/Library/Formula/fcl.rb
    brew install https://raw.github.com/golems/homebrew/master/Library/Formula/gtest.rb

After this you should be able to clone the dart repository (branch: robotics) and compile it.