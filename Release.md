# Checklist

1. Green build? Critical bugs/PRs?
2. Make sure CHANGELOG.md is updated.
3. Update version in:
 * `SQLite.swift.podspec`
 * `SQLite.xcodeproj/project.pbxproj`
 * `README.md`
 * `Documentation/Index.md`
4. Create a tag (`x.y.z`)
5. Push tag 
6. `$ pod trunk push`
7. Create a GitHub release
