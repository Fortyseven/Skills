---
name: imagedat
description: A tool to scan and reveal interesting information about images.
argument-hint: "<path>"
allowed-tools: read bash(exiftool *) bash(file *) bash(strings *) bash(binwalk *) bash(steghide *) bash(stat *) write edit
disable-model-invocation: true
---

# Scan For Interesting Information
Investigate the target image file for any interesting information that may be hidden within it. This could include metadata such as the camera model, GPS coordinates, or any other information that may be associated with the image. Pay special attention to any information that may be relevant to revealing details about an individual's private information.


# Guidelines

- When presenting ANY paths in your report, use the full path, including the domain and protocol (e.g., https://example.com/path).
- When locations are found, include a link to the location on Google Maps (e.g., https://www.google.com/maps/place/Location).

# Additional Items of Interest
- Physical addresses, phone numbers, email addresses, or any other contact information that may be associated with the target website. This information can be useful for social engineering attacks or for gathering more information about the organization behind the website.

# Steps
Create a TODO list:
- [ ] Run `exiftool $@` and analyze the results.
- [ ] Run `file $@` to determine the file type and analyze the results.
- [ ] Use `strings $@` to extract any readable text from the image file and analyze the results.
- [ ] Use `binwalk $@` to scan the image file for any embedded files or hidden data and analyze the results.
- [ ] Use `steghide` to check for any hidden data within the image file and analyze the results.
- [ ] Examine the image visually to look for any clues or hidden information that may not be immediately apparent from the metadata or file analysis. This could include looking for any unusual patterns, distortions, or anomalies in the image that may indicate the presence of hidden information.
- [ ] Look for any interesting information that stands out. This could include metadata such as the camera model, GPS coordinates, or any other information that may be associated with the image. Pay special attention to any information that may be relevant to revealing details about an individual's private information.
- [ ] Generate a report summarizing the findings from the scan. Include any interesting information that was discovered, along with any relevant context or insights that may be useful for further investigation. The report should be clear and concise, highlighting the most important findings from the scan. Save it to $@.report.md.
- [ ] Present your findings.
