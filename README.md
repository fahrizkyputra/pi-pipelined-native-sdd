# Pipelined Native SDD

A Pi skill for running independent implementation tasks while read-only reviewers work asynchronously. The main session remains the only writer.

## Install

For Pi: `pi install npm:pi-pipelined-native-sdd`

For other Agent Skills harnesses: `npx skills add fahrizkyputra/pi-pipelined-native-sdd --skill pipelined-native-sdd`

The full workflow requires asynchronous read-only review support. Installation in another harness does not verify that it can run the full workflow.

To try a local tarball, unpack it and run `pi install /absolute/path/to/unpacked/package`. Then use `/skill:pipelined-native-sdd` with an implementation plan. Use a harness with asynchronous review support for the full workflow. Superpowers is optional; task briefs can be written manually.
