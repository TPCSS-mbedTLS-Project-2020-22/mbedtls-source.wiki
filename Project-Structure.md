Folder structure to follow for the modules
```
.
├── Cargo.lock
├── Cargo.toml
├── src/
│   ├── lib.rs
│   ├── module_1.rs
│   ├── module_2.rs
│   ├── module_3.rs
│   ├── ...
│   ├── module_1/
│   ├── module_2/
│   ├── module_3/
│   ├── ...
├── examples/
│   ├── main.rs
│   │── ssl_tls/
│   │   │── main.rs
│   │   └── sub_main.rs
│   └── module_2/
│       ├── main.rs
│       └── sub_main.rs
│   └── ../
└── tests/
    ├── some-integration-tests.rs

```