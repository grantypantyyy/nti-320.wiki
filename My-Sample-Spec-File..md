    Summary: Randomly shares quotes of wisdom in your terminal
    Name: fortunecookie
    Version: 1.9
    Release: 2%{?dist}
    Group: Applications/File
    License: Public Domain
    Url: http://mama.indstate.edu/users/ice/fortunecookie
    Source: ftp://mama.indstate.edu/linux/tree/tree-%{version}.tgz
    Patch1: makeyourluckkeepgoing.patch
    Patch2: focusonyourlongtermgoal.patch
    Patch3: thefortuneyouseekisinanothercookie.patch
    Patch4: ICannotHelpYouImJustaCookie.patch
    BuildRoot: %{_tmppath}/%{name}-%{version}-%{release}-root-%(%{__id_u} -n)

    %description
    The fortunecookie utility will randomly share wisdom with you in your terminal, 
    much like debug messages.