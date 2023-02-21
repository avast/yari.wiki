
```bash
# Clone
git clone https://github.com/avast/yari --recursive

# Compile YARA
cd yari/yari-sys/yara
./bootstrap.sh && CFLAGS="-fPIC" ./configure --enable-debug --disable-shared --enable-static --enable-cuckoo --enable-magic --enable-dotnet --with-crypto && make clean && make

# Build and test
cd ../..
cargo test

# Run interactive cli
cargo run -p yari-cli
# I usually just test the cli using `time.now()` eval
>> time.now()
Integer(1676993435)
```