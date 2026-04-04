###

TEST_FILE ?= test.S

MICROCODE_DIR ?= $(abspath ../microcode/cce)
BP_AS ?= $(abspath ../bp-as)
TMP_DIR ?= /tmp

.DEFAULT: echo

echo:
	@echo "Usage: make test"
	@echo "Usage: make test TEST_FILE=<filename>.S"
	@echo "Usage: make pop-parser-test"
	@echo "MICROCODE_DIR: $(MICROCODE_DIR)"

test:
	python2 test.py -o $(TEST_FILE)
	cp test.S $(MICROCODE_DIR)/$(TEST_FILE)

pop-parser-test:
	@$(MAKE) -C .. as
	@$(BP_AS) -b -i pop_valid.S -o $(TMP_DIR)/pop_valid.mem > $(TMP_DIR)/pop_valid.log 2>&1
	@set +e; \
	$(BP_AS) -b -i pop_invalid_missing_dst.S -o $(TMP_DIR)/pop_invalid.mem > $(TMP_DIR)/pop_invalid.log 2>&1; \
	rc=$$?; \
	set -e; \
	if [ $$rc -eq 0 ]; then \
		echo "FAIL: invalid popd assembled successfully"; \
		exit 1; \
	fi; \
	grep -q "Error: popd requires 2 operands" $(TMP_DIR)/pop_invalid.log
	@set +e; \
	$(BP_AS) -b -i pop_invalid_poph_missing_dst.S -o $(TMP_DIR)/pop_invalid_poph.mem > $(TMP_DIR)/pop_invalid_poph.log 2>&1; \
	rc=$$?; \
	set -e; \
	if [ $$rc -eq 0 ]; then \
		echo "FAIL: invalid poph assembled successfully"; \
		exit 1; \
	fi; \
	grep -q "Error: poph requires 2 operands" $(TMP_DIR)/pop_invalid_poph.log
	@echo "PASS: pop parser regression test"

clean:
	rm -f $(TEST_FILE) $(MICROCODE_DIR)/$(TEST_FILE)
	rm -f $(TMP_DIR)/pop_valid.mem $(TMP_DIR)/pop_valid.log
	rm -f $(TMP_DIR)/pop_invalid.mem $(TMP_DIR)/pop_invalid.log
	rm -f $(TMP_DIR)/pop_invalid_poph.mem $(TMP_DIR)/pop_invalid_poph.log

