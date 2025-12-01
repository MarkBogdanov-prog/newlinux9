# Compiler and flags
CXX := g++
CXXFLAGS := -std=c++17 -O2 -pthread -Wall -Wextra
FUSE_CXXFLAGS := -std=c++17 -O2 -D_FILE_OFFSET_BITS=64 -DFUSE_USE_VERSION=31
FUSE_LIBS := -lfuse3

# Directories
SRC_DIR := src
BUILD_DIR := build

# Source files
SHELL_SOURCES := $(SRC_DIR)/main.cpp $(SRC_DIR)/shell.cpp $(SRC_DIR)/vfs_manager.cpp
FUSE_SOURCES := $(SRC_DIR)/etc_fuse.cpp

# Targets
KUBSH_TARGET := $(BUILD_DIR)/kubsh
FUSE_TARGET := $(BUILD_DIR)/etc_fuse

.PHONY: all clean release test fuse run install-deps help check

all: release

release: $(KUBSH_TARGET) $(FUSE_TARGET)

$(KUBSH_TARGET): $(SHELL_SOURCES) $(SRC_DIR)/shell.h $(SRC_DIR)/vfs_manager.h
	@echo "Building kubsh shell..."
	@mkdir -p $(BUILD_DIR)
	$(CXX) $(CXXFLAGS) -o $(KUBSH_TARGET) $(SHELL_SOURCES)

$(FUSE_TARGET): $(FUSE_SOURCES)
	@echo "Building FUSE module..."
	@mkdir -p $(BUILD_DIR)
	$(CXX) $(FUSE_CXXFLAGS) -o $(FUSE_TARGET) $(FUSE_SOURCES) $(FUSE_LIBS)

fuse: $(FUSE_TARGET)

run: $(KUBSH_TARGET)
	./$(KUBSH_TARGET)

test: release
	@echo "Build test completed successfully"
	@echo "Files created in $(BUILD_DIR)/:"
	@ls -la $(BUILD_DIR)/ 2>/dev/null || echo "Build directory not found"

check: release
	@echo "Running comprehensive tests..."
	chmod +x check.sh
	./check.sh

clean:
	rm -rf $(BUILD_DIR)

install-deps:
	@echo "Installing dependencies..."
	sudo apt-get update
	sudo apt-get install -y build-essential libfuse3-dev pkg-config fuse3

help:
	@echo "Available targets:"
	@echo "  all         - Build everything (default)"
	@echo "  release     - Build release version"
	@echo "  fuse        - Build only FUSE module"
	@echo "  run         - Run kubsh shell"
	@echo "  test        - Basic build test"
	@echo "  check       - Run comprehensive tests"
	@echo "  clean       - Remove build directory"
	@echo "  install-deps - Install build dependencies"
	@echo "  help        - Show this help"

.DEFAULT_GOAL := all