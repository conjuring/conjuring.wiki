# 21 Jun 2019

- Time: 1:30h (scheduled) to 3h (incl. breaks/research)
- Attending ([Hangouts](https://hangouts.google.com/group/rf88s6iMa12bQ9X99))
    + Casper da Costa-Luis
    + Jonathan Reades
    + Daniel Arribas-Bel
    + Steffen Zschaler
- Documents
    + [project board][project-1] - to fill in
    + [issues]
    + [readme]
    + [Conjuring Personas](https://docs.google.com/document/d/18d8Gxonc_txNhsKqxS8v4OMpkrlfnioBiyeloVOg3_w/edit#)

[project-1]: https://github.com/casperdcl/conjuring/projects/1
[issues]: https://github.com/casperdcl/conjuring/issues
[readme]: https://github.com/casperdcl/conjuring

----

- SSL only as an option to avoid scary-looking security exceptions
- WiFi favoured over Ethernet (in docs)
    + password/pairing
- instructions/script option to (on bootup)
    + auto-start WiFi hotspot
    + `sshserver`
    + docker container with mounted shared folder(s)
    + monitor for USB storage devices containing additional config
        * one-way sync/two-way sync/overwrite into shared folder
- separate user dirs and shared dir

## Different end-user workflows

[Refer to Google Doc (Conjuring Personas)](https://docs.google.com/document/d/18d8Gxonc_txNhsKqxS8v4OMpkrlfnioBiyeloVOg3_w/edit#)

### Power Users
- customisable base `Dockerfile`
    + `FROM ubuntu or jupyterhub`
    + completely empty otherwise
    + can replace with your own base `Dockerfile`
- have `Dockerfile.conjuring`
    + `FROM <baseimg (above)> ...`

### Script Kiddies
- e.g. instructions for generating `environment.yml`/`requirements.txt`

## Hardware

- physical button for WiFi pairing?
- <https://www.aleutia.com> (T1, R50)
- <https://www.pcspecialist.co.uk> highly customisable
    + [fanless, ~£600 32G RAM corei5 256G SSD](https://www.pcspecialist.co.uk/computers/intel-silent-pc/)
    + [GPU & fan](https://www.pcspecialist.co.uk/computers/intel-sff-gaming/)
- Raspberry Pi probably not powerful enough for jupyterhub
    + [kidig/rpi-jupyter-lab](https://github.com/kidig/rpi-jupyter-lab) "slow at best" but nice proof-of-concept

# 2 Jul 2019

- Time: 1:30h (scheduled) to 3h (incl. breaks/research)
- Attending ([Hangouts](https://hangouts.google.com/call/qAMWoF0yVt-z21Q8lG2hAEEI))
    + Casper da Costa-Luis
    + Jonathan Reades
    + Steffen Zschaler
- Documents
    + [project board][project-1] - to fill in
    + [issues]
    + [readme]

----

- User options
    + simplest: copy conjuring and modify `custom/` in-place
    + advanced: fork conjuring, `git rm -rf custom/`, `git sumbodule add <repo> custom`
    + anything in-between
- copy user directories (and config?) into `/media/*/conjuring/download` if exists
- must have all config in current or subdirectory due to docker context

## TODO
- Jon: test pre-alpha version
- Jon: organise next meeting
- Casper/everyone: more documentation
- Casper: add persistent home folders
