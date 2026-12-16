# Torrenting (P2P)

People use BitTorrent technology to download files from multiple users over the internet.

Popular torrent clients include:
- qBittorrent
- Transmission (particularly popular on macOS)
- Deluge
- µTorrent

Torrenting itself is legal, but downloading copyrighted movies without authorization can violate copyright laws. 
Untrusted torrents can also contain malware.


## Main risks of torrenting

| Risk                   | Risk level | Explanation                                                                      |
| ---------------------- | ---------- | -------------------------------------------------------------------------------- |
| Malware                | High       | Files disguised as movies may contain malicious software.                        |
| IP address exposure    | High       | Other torrent participants can see your public IP address.                       |
| Copyright infringement | High       | Downloading and sharing unauthorized movies may have legal consequences.         |
| Phishing websites      | High       | Torrent websites may contain malicious advertisements and fake download buttons. |
| Hardware damage        | Very low   | Normal torrenting will not damage your M2 Pro processor.                         |
| SSD wear               | Low        | Ordinary downloading causes negligible additional SSD wear.                      |

## How to make torrenting safer

- **Use Transmission:** Download it exclusively from its official website.
- **Use a reputable VPN:** It can conceal your home IP address from torrent participants, but it doesn't prevent malware or make copyright infringement legal.
- **Check file extensions:** Prefer expected video formats such as `.mkv`, `.mp4` and `.avi`. These are generally lower risk, but not completely immune to security vulnerabilities.
- **Avoid executable files:** Never open unexpected `.dmg`, `.pkg`, `.app`, `.command` or `.sh` files.
- **Keep Gatekeeper and XProtect enabled:** These are built-in macOS security protections.
- **Keep macOS and VLC updated:** This reduces exposure to known vulnerabilities.
- **Use authorized, trustworthy torrent sources:** High seeder counts alone do not guarantee safety.

## Is a VPN necessary?

A VPN isn't necessary for torrenting to function, but it can improve network privacy.

| Privacy consideration            | Without VPN | With properly configured VPN |
| -------------------------------- | ----------- | ---------------------------- |
| Public IP visible to peers       | Yes         | VPN server IP instead        |
| ISP can identify torrent traffic | Potentially | Generally harder             |
| Malware protection               | No          | No guarantee                 |
| Complete anonymity               | No          | No                           |
| Copyright protection             | No          | No                           |

If using a VPN, choose one that supports P2P traffic and has a kill switch.


## Torrent terminology

| Term        | Meaning                                                                   |
| ----------- | ------------------------------------------------------------------------- |
| Seeders     | People sharing the complete file.                                         |
| Peers       | People participating in the file transfer.                                |
| Leechers    | People who are still downloading the file.                                |
| Seeding     | Uploading downloaded content to other users.                              |
| Ratio       | Amount uploaded relative to amount downloaded.                            |
| Magnet link | A link identifying the torrent without requiring a separate torrent file. |

Generally, torrents with more active seeders are more likely to download successfully.
