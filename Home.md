# Setup script revision notes
+ [1.0.4](https://github.com/susanBuck/e28-api/commit/ed6981c8eef8c3045e0ec1c82ff391bc1fb6a6fc)
    + Ensure that filemode=false before doing git pull to update core
+ [1.0.3](https://github.com/susanBuck/e28-api/commit/68ef73c6593e5008fe2fd57268f6e34bda0d46d9)
    + When cloning e28-core, explicitly set git filemode=false
+ [1.0.2](https://github.com/susanBuck/e28-api/commit/7cc4afbfe6f8215953b0ed95fe886ef449a9a3c5#diff-8fb6d5f37e8055ce720bd0b1d56587f88c0071f285966ba17e72b2b12672aa73)
    + Fix for when e28-api/core was passing as a correct directory from which to run setup script
+ [1.0.1](https://github.com/susanBuck/e28-api/commit/522fa5e1846b0b3451e705f4bf3804209630c279#diff-8fb6d5f37e8055ce720bd0b1d56587f88c0071f285966ba17e72b2b12672aa73)
    + Updated how paths are resolved to not rely on `realpath` as it may not exist on all systems ([ref](https://github.com/susanBuck/e28-fall20/issues/39))
    + Put in check to make sure setup script is being run from the correct directory
+ 1.0.0 
    + Release as of Week 10 videos being posted