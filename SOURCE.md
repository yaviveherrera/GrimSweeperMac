# Grim Sweeper 0.35: full source code

Every source file of Grim Sweeper, one after another. To rebuild the project, copy each block into a file with the name shown above it, keeping the folders. The README explains what each file does and how to build it.

Binary files are not in this document (see "Files not included" in the README).

## Contents

- `go.mod`
- `main.go`
- `scan.go`
- `dbpf.go`
- `names.go`
- `index.go`
- `report.go`
- `ask.go`
- `conflict.go`
- `live.go`
- `server.go`
- `welcome.go`
- `dialog.go`
- `unzip.go`
- `s2pack.go`
- `assets.go`
- `i18n.go`
- `lang.go`
- `macapp.go`
- `build_mac.sh`
- `Info.plist`
- `tools/mkrsrc/main.go`
- `i18n/dict.py`
- `i18n/rules.py`
- `i18n/engine2.js`
- `i18n/build.py`
- `i18n/tr/c1.py`
- `i18n/tr/c2.py`
- `i18n/tr/c3.py`
- `i18n/tr/c4.py`
- `i18n/tr/c5.py`

## go.mod

SHA-256: `fa601c2ab87585cbb711f0c2d26d6cbba6cde864cbfa3efa94c6823a18f8346e`

~~~~text
module sims2scan

go 1.24
~~~~

## main.go

SHA-256: `60ac9092cfc6cb6dc7902385fbc95c6892017fb49b958ad5270afeff429d2c8a`

~~~~go
package main

import (
	"bufio"
	"flag"
	"fmt"
	"os"
	"os/exec"
	"path/filepath"
	"runtime"
	"strings"
)

const version = "0.35"
const appName = "Grim Sweeper"

func home() string {
	h, _ := os.UserHomeDir()
	return h
}

func isDir(p string) bool {
	st, err := os.Stat(p)
	return err == nil && st.IsDir()
}

// findDownloads looks in the usual places for every edition of the game.
func findDownloads() []string {
	h := home()
	var docs []string
	for _, d := range []string{"Documents", "Documentos", "My Documents",
		filepath.Join("OneDrive", "Documents"), filepath.Join("OneDrive", "Documentos")} {
		docs = append(docs, filepath.Join(h, d))
	}
	seen := map[string]bool{}
	var found []string
	add := func(p string) {
		if !isDir(p) {
			return
		}
		key := strings.ToLower(p)
		if real, err := filepath.EvalSymlinks(p); err == nil {
			key = strings.ToLower(real)
		}
		if !seen[key] {
			seen[key] = true
			found = append(found, p)
		}
	}
	for _, d := range docs {
		ea := filepath.Join(d, "EA Games")
		ents, err := os.ReadDir(ea)
		if err != nil {
			continue
		}
		for _, e := range ents {
			n := e.Name()
			// The Sims 2, The Sims™ 2 Ultimate Collection, The Sims 2 Legacy ...
			if e.IsDir() && strings.Contains(n, "Sims") && strings.Contains(n, "2") {
				add(filepath.Join(ea, n, "Downloads"))
			}
		}
	}
	// Mac Super Collection
	add(filepath.Join(h, "Library", "Containers", "com.aspyr.sims2.appstore", "Data", "Library", "Application Support", "Aspyr", "The Sims 2", "Downloads"))
	add(filepath.Join(h, "Library", "Application Support", "Aspyr", "The Sims 2", "Downloads"))
	return found
}

func openInBrowser(p string) {
	switch runtime.GOOS {
	case "windows":
		exec.Command("rundll32", "url.dll,FileProtocolHandler", p).Start()
	case "darwin":
		exec.Command("open", p).Start()
	default:
		exec.Command("xdg-open", p).Start()
	}
}

// saveReport writes the plain copy of the report, falling back to the home
// folder when the program's folder cannot be written to.
func saveReport(dest string, rep *Report) (string, error) {
	html, err := render(rep)
	if err != nil {
		return dest, err
	}
	if err = os.WriteFile(dest, html, 0o644); err != nil {
		alt := filepath.Join(home(), "Grim Sweeper Report.html")
		if err2 := os.WriteFile(alt, html, 0o644); err2 == nil {
			return alt, nil
		}
		return dest, err
	}
	return dest, nil
}

func main() {
	dir := flag.String("dir", "", "Downloads folder to check (found automatically when left out)")
	out := flag.String("out", "", "where to save the report (HTML)")
	noOpen := flag.Bool("no-open", false, "only save the report file, do not open it")
	noBrowser := flag.Bool("no-browser", false, "keep running for the report buttons but do not open a browser")
	// old macOS versions pass a -psn_ argument to apps opened from the Finder
	args := os.Args[:1]
	for _, a := range os.Args[1:] {
		if !strings.HasPrefix(a, "-psn_") {
			args = append(args, a)
		}
	}
	os.Args = args
	flag.Parse()
	app := inMacApp()
	interactive := *dir == "" && flag.NArg() == 0 && !*noOpen && !app
	in := bufio.NewReader(os.Stdin)
	finish := func(code int) {
		if interactive {
			fmt.Print(T("\nPress Enter to close this window."))
			in.ReadString('\n')
		}
		os.Exit(code)
	}

	uiLang = loadSettings().Lang
	if uiLang == "" {
		uiLang = systemLang()
	}
	fmt.Printf("%s %s\n", appName, version)
	fmt.Println(T("The scan only reads your files. Your files are never deleted."))
	fmt.Println(T("Files are moved or unzipped only when you click a button in the report."))
	fmt.Println()

	root := *dir
	if root == "" && flag.NArg() > 0 {
		root = flag.Arg(0) // a folder dragged onto the program
	}
	if root == "" {
		found := findDownloads()
		switch len(found) {
		case 0:
			if app {
				root = macPickFolder(T("Choose your Sims 2 Downloads folder"))
				if root == "" {
					os.Exit(0)
				}
				break
			}
			fmt.Println(T("I could not find a Sims 2 Downloads folder in the usual places."))
			fmt.Println(T("Drag your Downloads folder onto this program, or paste its full path here and press Enter:"))
			line, _ := in.ReadString('\n')
			root = strings.Trim(strings.TrimSpace(line), `"'`)
		case 1:
			root = found[0]
		default:
			if app {
				root = macPickFromList(T("Grim Sweeper found more than one Downloads folder. Which one should it check?"), found)
				if root == "" {
					os.Exit(0)
				}
				break
			}
			fmt.Println(T("I found more than one Downloads folder:"))
			for i, f := range found {
				fmt.Printf("  %d. %s\n", i+1, f)
			}
			fmt.Print(T("Type the number of the one to check and press Enter: "))
			line, _ := in.ReadString('\n')
			n := 0
			fmt.Sscanf(strings.TrimSpace(line), "%d", &n)
			if n < 1 || n > len(found) {
				n = 1
			}
			root = found[n-1]
		}
	}
	if !isDir(root) {
		fmt.Printf(T("This is not a folder I can open: %s\n"), root)
		if app {
			macAlert(fmt.Sprintf(T("This is not a folder I can open: %s\n"), root))
		}
		finish(1)
	}
	root, _ = filepath.Abs(root)

	dest := *out
	if dest == "" {
		dest = "Grim Sweeper Report.html"
		if exe, e := os.Executable(); e == nil {
			dest = filepath.Join(filepath.Dir(exe), dest)
		}
		if app {
			// never write inside the app itself: keep it next to the game's Downloads folder
			dest = filepath.Join(filepath.Dir(root), "Grim Sweeper Report.html")
		}
	}
	// the plain way: scan right here in this window
	scanHere := func() {
		fmt.Println(T("Checking:"), root)
		rep, err := scan(root, func(s string) { fmt.Println(s) })
		if err != nil {
			fmt.Println(T("Something went wrong:"), err)
			finish(1)
		}
		saved, err := saveReport(dest, rep)
		if err != nil {
			fmt.Println(T("I could not save the report:"), err)
			finish(1)
		}
		fmt.Printf(T("\nDone in %s. %d packages checked.\n"), rep.Elapsed, rep.Packages)
		fmt.Println(T("Report saved to:"), saved)
		dest = saved
	}
	if *noOpen {
		scanHere()
		finish(0)
	}
	_, url, err := startLive(root, dest)
	if err != nil {
		// no local server this time: scan here and open the saved file
		fmt.Println(T("Move buttons are not available this time:"), err)
		if app {
			macAlert(T("Grim Sweeper could not start:") + " " + err.Error())
		}
		scanHere()
		openInBrowser(dest)
		finish(0)
	}
	fmt.Println(T("Your browser is opening Grim Sweeper. Choose your language there and press the button to start reading your files."))
	fmt.Println(T("If it does not open, paste this address in your browser:"), url)
	fmt.Println(T("KEEP THIS WINDOW OPEN while you use the report. The buttons that move files need it."))
	fmt.Println(T("When you are done, press Enter here or close this window."))
	if !*noBrowser {
		openInBrowser(url)
	}
	if app {
		select {} // runs until "Close Grim Sweeper" in the browser
	}
	in.ReadString('\n')
	os.Exit(0)
	finish(0)
}
~~~~

## scan.go

SHA-256: `dc1132662782d5eb1b0c472dcbfb4fad339b56d2e91a941b2a5c3bf1cf57ea79`

~~~~go
package main

import (
	"crypto/sha1"
	"encoding/binary"
	"fmt"
	"io"
	"io/fs"
	"os"
	"path/filepath"
	"regexp"
	"runtime"
	"sort"
	"strings"
	"sync"
	"time"
)

type FileRec struct {
	Rel, Abs  string
	Size      int64
	Order     int // load order rank, higher loads later
	Resources int
	dupGroup  int // 0 = unique, otherwise id of identical file group
}

type Problem struct{ File, Reason string }

type DupGroup struct {
	Files  []string
	Size   int64
	Wasted int64
}

type ConflictItem struct {
	Type, Name, ID string
	Same           bool
}

type ConflictGroup struct {
	Kind      string // "mod", "override", "redundant"
	Files     []string
	Winner    string
	Total     int
	Same      int
	Differ    int
	TypeCount string
	Items     []ConflictItem
	More      int
}

type GUIDUse struct{ File, Object string }

type GUIDGroup struct {
	GUID string
	Uses []GUIDUse
	Sec  string // guidSame, guidSimilar or guidOther
}

type NameGroup struct {
	Name  string
	Files []string
}

type ExtCount struct {
	Ext   string
	Count int
}

type Report struct {
	Root       string
	When       string
	Elapsed    string
	Version    string
	Lang       string // "en", "es" or "" (not chosen yet)
	Packages   int
	Folders    int
	Resources  int
	TotalBytes int64

	Broken       []Problem
	WrongGame    []Problem
	Damaged      []Problem
	EmptyPkgs    []Problem // valid package files with nothing inside
	ModConflicts []ConflictGroup
	Overrides    []ConflictGroup
	Redundant    []ConflictGroup
	GUIDs        []GUIDGroup // every group; the three lists below split it by file names
	GUIDSame     []GUIDGroup
	GUIDSimilar  []GUIDGroup
	GUIDOther    []GUIDGroup
	DupFiles     []DupGroup
	DupWasted    int64
	SameName     []NameGroup
	NotInstalled []string
	Misnamed     []string
	Deep         []string
	LongPaths    []string
	Junk         []string
	EmptyDirs    []string
	OtherExt     []ExtCount
	OtherTotal   int
	Index        []FileIdx

	Live      bool // report is shown by the running program
	Token     string
	TestRoot  string
	RarsRoot  string
	EmptyRoot string
	PacksRoot string
}

const maxItemsPerGroup = 30

type resRun struct{ ents []Entry }

// loadLess orders two relative paths the way the game is believed to read
// them: alphabetical, ignoring case, with a folder's subfolders read before
// the loose files sitting directly in that folder.
func loadLess(a, b string) bool {
	pa, pb := strings.Split(a, "/"), strings.Split(b, "/")
	for i := 0; i < len(pa) && i < len(pb); i++ {
		aDir, bDir := i < len(pa)-1, i < len(pb)-1
		if aDir != bDir {
			return aDir
		}
		la, lb := strings.ToLower(pa[i]), strings.ToLower(pb[i])
		if la != lb {
			return la < lb
		}
		if pa[i] != pb[i] {
			return pa[i] < pb[i]
		}
	}
	return len(pa) < len(pb)
}

func hasSuffixFold(s, suf string) bool {
	return len(s) >= len(suf) && strings.EqualFold(s[len(s)-len(suf):], suf)
}

// emptyReason explains an empty package in plain words. dirOnly is true when
// the file holds nothing but a compression list (DIR), which is just as empty.
func emptyReason(size int64, dirOnly bool) string {
	if dirOnly {
		return fmt.Sprintf("Holds only a compression list and no real content (%s). The game loads nothing from it.", humanBytes(size))
	}
	return fmt.Sprintf("Only the package header, with 0 items inside (%s). The game loads nothing from it.", humanBytes(size))
}

func scan(root string, progress func(string)) (*Report, error) {
	start := time.Now()
	rep := &Report{Root: root, When: start.Format("2 Jan 2006, 15:04"), Version: version, Lang: uiLang}

	// ---- 1. walk the folder -------------------------------------------------
	progress(T("Looking through folders..."))
	var files []*FileRec
	otherExt := map[string]int{}
	dirHasContent := map[string]bool{}
	var allDirs []string
	err := filepath.WalkDir(root, func(p string, d fs.DirEntry, err error) error {
		if err != nil {
			return nil // unreadable entry, skip it
		}
		rel, _ := filepath.Rel(root, p)
		rel = filepath.ToSlash(rel)
		if rel == "." {
			return nil
		}
		name := d.Name()
		if d.IsDir() {
			if name == "__MACOSX" {
				rep.Junk = append(rep.Junk, rel+"/")
				return filepath.SkipDir
			}
			rep.Folders++
			allDirs = append(allDirs, rel)
			return nil
		}
		if d.Type()&fs.ModeSymlink != 0 {
			return nil
		}
		// mark every parent folder as non empty
		for dir := filepath.ToSlash(filepath.Dir(rel)); dir != "."; dir = filepath.ToSlash(filepath.Dir(dir)) {
			if dirHasContent[dir] {
				break
			}
			dirHasContent[dir] = true
		}
		lower := strings.ToLower(name)
		ext := strings.ToLower(filepath.Ext(name))
		depth := strings.Count(rel, "/")
		switch {
		case ext == ".package":
			inf, e := d.Info()
			if e != nil {
				return nil
			}
			files = append(files, &FileRec{Rel: rel, Abs: p, Size: inf.Size()})
			rep.TotalBytes += inf.Size()
			if strings.HasSuffix(strings.TrimSuffix(lower, ".package"), ".package") {
				rep.Misnamed = append(rep.Misnamed, rel)
			}
			if depth >= 5 {
				rep.Deep = append(rep.Deep, rel)
			}
			if len(p) > 259 {
				rep.LongPaths = append(rep.LongPaths, rel)
			}
		case lower == "desktop.ini" || ext == ".lnk":
			// Windows bookkeeping and shortcuts (the Scriptorium uses .lnk), leave alone
		case lower == ".ds_store" || lower == "thumbs.db" || strings.HasPrefix(name, "._"):
			rep.Junk = append(rep.Junk, rel)
		case ext == ".zip" || ext == ".rar" || ext == ".7z" || ext == ".sims2pack":
			rep.NotInstalled = append(rep.NotInstalled, rel)
		case strings.Contains(lower, ".package") || ext == ".off" || ext == ".disabled" || ext == ".bak":
			rep.Misnamed = append(rep.Misnamed, rel)
		default:
			if ext == "" {
				ext = "(no extension)"
			}
			otherExt[ext]++
			rep.OtherTotal++
		}
		return nil
	})
	if err != nil {
		return nil, err
	}
	for _, d := range allDirs {
		if !dirHasContent[d] {
			rep.EmptyDirs = append(rep.EmptyDirs, d+"/")
		}
	}
	for e, c := range otherExt {
		rep.OtherExt = append(rep.OtherExt, ExtCount{e, c})
	}
	sort.Slice(rep.OtherExt, func(i, j int) bool { return rep.OtherExt[i].Count > rep.OtherExt[j].Count })
	rep.Packages = len(files)

	sort.Slice(files, func(i, j int) bool { return loadLess(files[i].Rel, files[j].Rel) })
	for i, f := range files {
		f.Order = i
	}

	// ---- 2. read every package index ---------------------------------------
	progress(fmt.Sprintf(T("Reading %d package files..."), len(files)))
	workers := runtime.NumCPU()
	if workers > 8 {
		workers = 8
	}
	type idxResult struct {
		entries []Entry
		prob    *Problem
		kind    int // 1 broken, 2 wrong game, 3 damaged, 4 empty
	}
	results := make([]idxResult, len(files))
	var wg sync.WaitGroup
	jobs := make(chan int, 256)
	var done int64
	var mu sync.Mutex
	for w := 0; w < workers; w++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			for i := range jobs {
				f := files[i]
				info, e := readIndex(f.Abs, int32(i))
				r := idxResult{}
				switch {
				case e != nil && info != nil && info.Major != 1:
					r.prob, r.kind = &Problem{f.Rel, e.Error()}, 2
				case e != nil:
					r.prob, r.kind = &Problem{f.Rel, e.Error()}, 1
				default:
					r.entries = info.Entries
					content := 0 // resources other than the compression list
					for _, x := range info.Entries {
						if x.Type != tDIR {
							content++
						}
					}
					if info.BadEntries > 0 {
						r.prob, r.kind = &Problem{f.Rel, fmt.Sprintf("%d of %d resources point past the end of the file, the download was probably cut short", info.BadEntries, info.BadEntries+len(info.Entries))}, 3
					} else if content == 0 {
						r.prob, r.kind = &Problem{f.Rel, emptyReason(f.Size, len(info.Entries) > 0)}, 4
					}
				}
				results[i] = r
				mu.Lock()
				done++
				if done%2000 == 0 {
					progress(fmt.Sprintf(T("  ...%d of %d"), done, len(files)))
				}
				mu.Unlock()
			}
		}()
	}
	for i := range files {
		jobs <- i
	}
	close(jobs)
	wg.Wait()

	var all []Entry
	total := 0
	for _, r := range results {
		total += len(r.entries)
	}
	all = make([]Entry, 0, total)
	for i, r := range results {
		files[i].Resources = len(r.entries)
		all = append(all, r.entries...)
		if r.prob != nil {
			switch r.kind {
			case 1:
				rep.Broken = append(rep.Broken, *r.prob)
			case 2:
				rep.WrongGame = append(rep.WrongGame, *r.prob)
			case 3:
				rep.Damaged = append(rep.Damaged, *r.prob)
			case 4:
				rep.EmptyPkgs = append(rep.EmptyPkgs, *r.prob)
			}
		}
		results[i].entries = nil
	}
	rep.Resources = len(all)

	// ---- 3. byte identical files -------------------------------------------
	progress(T("Checking for identical files..."))
	bySize := map[int64][]int{}
	for i, f := range files {
		if f.Size > 0 {
			bySize[f.Size] = append(bySize[f.Size], i)
		}
	}
	var cand []int
	for _, g := range bySize {
		if len(g) > 1 {
			cand = append(cand, g...)
		}
	}
	hashes := make(map[int][20]byte, len(cand))
	hjobs := make(chan int, 64)
	for w := 0; w < workers; w++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			for i := range hjobs {
				fh, e := os.Open(files[i].Abs)
				if e != nil {
					continue
				}
				h := sha1.New()
				_, e = io.Copy(h, fh)
				fh.Close()
				if e != nil {
					continue
				}
				var sum [20]byte
				copy(sum[:], h.Sum(nil))
				mu.Lock()
				hashes[i] = sum
				mu.Unlock()
			}
		}()
	}
	for _, i := range cand {
		hjobs <- i
	}
	close(hjobs)
	wg.Wait()
	byHash := map[[20]byte][]int{}
	for i, h := range hashes {
		byHash[h] = append(byHash[h], i)
	}
	gid := 0
	for _, g := range byHash {
		if len(g) < 2 {
			continue
		}
		gid++
		sort.Ints(g)
		dg := DupGroup{Size: files[g[0]].Size, Wasted: files[g[0]].Size * int64(len(g)-1)}
		for _, i := range g {
			files[i].dupGroup = gid
			dg.Files = append(dg.Files, files[i].Rel)
		}
		rep.DupWasted += dg.Wasted
		rep.DupFiles = append(rep.DupFiles, dg)
	}
	sort.Slice(rep.DupFiles, func(i, j int) bool {
		if rep.DupFiles[i].Wasted != rep.DupFiles[j].Wasted {
			return rep.DupFiles[i].Wasted > rep.DupFiles[j].Wasted
		}
		return rep.DupFiles[i].Files[0] < rep.DupFiles[j].Files[0]
	})

	// same file name, different content, different folders
	byName := map[string][]int{}
	for i, f := range files {
		n := strings.ToLower(filepath.Base(f.Rel))
		byName[n] = append(byName[n], i)
	}
	for _, g := range byName {
		if len(g) < 2 {
			continue
		}
		distinct := map[int]bool{}
		uniq := 0
		for _, i := range g {
			if files[i].dupGroup == 0 {
				uniq++
			} else {
				distinct[files[i].dupGroup] = true
			}
		}
		if uniq+len(distinct) < 2 {
			continue // all copies identical, already listed as duplicates
		}
		ng := NameGroup{Name: filepath.Base(files[g[0]].Rel)}
		for _, i := range g {
			ng.Files = append(ng.Files, fmt.Sprintf("%s  (%s)", files[i].Rel, humanBytes(files[i].Size)))
		}
		rep.SameName = append(rep.SameName, ng)
	}
	sort.Slice(rep.SameName, func(i, j int) bool {
		return strings.ToLower(rep.SameName[i].Name) < strings.ToLower(rep.SameName[j].Name)
	})

	// ---- 4. the same resource in more than one file -----------------------
	progress(fmt.Sprintf(T("Comparing %d resources across files..."), len(all)))
	sort.Slice(all, func(i, j int) bool {
		a, b := &all[i], &all[j]
		if a.Type != b.Type {
			return a.Type < b.Type
		}
		if a.Group != b.Group {
			return a.Group < b.Group
		}
		if a.InstHi != b.InstHi {
			return a.InstHi < b.InstHi
		}
		if a.Inst != b.Inst {
			return a.Inst < b.Inst
		}
		return a.File < b.File
	})
	sets := map[string][]resRun{}
	var objds, modelEnts []Entry
	for i := 0; i < len(all); {
		j := i + 1
		for j < len(all) && all[j].Type == all[i].Type && all[j].Group == all[i].Group && all[j].InstHi == all[i].InstHi && all[j].Inst == all[i].Inst {
			j++
		}
		e := all[i]
		if e.Type == tOBJD {
			objds = append(objds, all[i:j]...)
		}
		if e.Type == tSTR && e.Inst == 0x85 {
			modelEnts = append(modelEnts, all[i:j]...)
		}
		if j-i > 1 && e.Type != tDIR && e.Group != groupLocal {
			// one entry per file
			var ents []Entry
			for k := i; k < j; k++ {
				if len(ents) == 0 || ents[len(ents)-1].File != all[k].File {
					ents = append(ents, all[k])
				}
			}
			if len(ents) > 1 {
				key := make([]byte, 0, len(ents)*4)
				for _, x := range ents {
					key = binary.LittleEndian.AppendUint32(key, uint32(x.File))
				}
				sets[string(key)] = append(sets[string(key)], resRun{ents})
			}
		}
		i = j
	}

	type setJob struct {
		key  string
		runs []resRun
	}
	sjobs := make(chan setJob, 64)
	var groups []ConflictGroup
	for w := 0; w < workers; w++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			for sj := range sjobs {
				g, ok := buildGroup(files, sj.runs)
				if !ok {
					continue
				}
				mu.Lock()
				groups = append(groups, g)
				mu.Unlock()
			}
		}()
	}
	for k, r := range sets {
		sjobs <- setJob{k, r}
	}
	close(sjobs)
	wg.Wait()
	sort.Slice(groups, func(i, j int) bool {
		if groups[i].Differ != groups[j].Differ {
			return groups[i].Differ > groups[j].Differ
		}
		if groups[i].Total != groups[j].Total {
			return groups[i].Total > groups[j].Total
		}
		return groups[i].Files[0] < groups[j].Files[0]
	})
	for _, g := range groups {
		switch g.Kind {
		case "mod":
			rep.ModConflicts = append(rep.ModConflicts, g)
		case "override":
			rep.Overrides = append(rep.Overrides, g)
		default:
			rep.Redundant = append(rep.Redundant, g)
		}
	}

	// ---- 5. object GUIDs ---------------------------------------------------
	progress(fmt.Sprintf(T("Checking %d object IDs..."), len(objds)))
	sort.Slice(objds, func(i, j int) bool {
		if objds[i].File != objds[j].File {
			return objds[i].File < objds[j].File
		}
		return objds[i].Offset < objds[j].Offset
	})
	type guidUse struct {
		file  int32
		name  string
		local bool
	}
	guids := map[uint32][]guidUse{}
	objNames := map[int32][]string{}
	objIDs := map[int32][]string{}
	var fh *os.File
	cur := int32(-1)
	for _, e := range objds {
		if e.File != cur {
			if fh != nil {
				fh.Close()
			}
			fh, _ = os.Open(files[e.File].Abs)
			cur = e.File
		}
		if fh == nil {
			continue
		}
		data, err := readResource(fh, e, 0x60)
		if err != nil || len(data) < 0x60 {
			continue
		}
		if n := cString(data[:64]); n != "" && !tileName.MatchString(n) && len(objNames[e.File]) < 6 {
			dup := false
			for _, x := range objNames[e.File] {
				dup = dup || x == n
			}
			if !dup {
				objNames[e.File] = append(objNames[e.File], n)
			}
		}
		guid := binary.LittleEndian.Uint32(data[0x5C:])
		if guid == 0 {
			continue
		}
		if n := cString(data[:64]); !tileName.MatchString(n) && len(objIDs[e.File]) < 4 {
			id := fmt.Sprintf("0x%08X", guid)
			if n != "" {
				id = n + " (" + id + ")"
			}
			objIDs[e.File] = append(objIDs[e.File], id)
		}
		guids[guid] = append(guids[guid], guidUse{e.File, cString(data[:64]), e.Group == groupLocal})
	}
	if fh != nil {
		fh.Close()
	}
	models := readModels(files, modelEnts)

	for guid, uses := range guids {
		fileSet := map[int32]bool{}
		anyLocal := false
		dupIDs := map[int]bool{}
		allDup := true
		for _, u := range uses {
			fileSet[u.file] = true
			anyLocal = anyLocal || u.local
			if d := files[u.file].dupGroup; d == 0 {
				allDup = false
			} else {
				dupIDs[d] = true
			}
		}
		if len(fileSet) < 2 || !anyLocal {
			continue
		}
		if allDup && len(dupIDs) == 1 {
			continue // identical files, already reported
		}
		gg := GUIDGroup{GUID: fmt.Sprintf("0x%08X", guid)}
		seen := map[int32]bool{}
		for _, u := range uses {
			if seen[u.file] {
				continue
			}
			seen[u.file] = true
			gg.Uses = append(gg.Uses, GUIDUse{files[u.file].Rel, u.name})
		}
		// load order, so the last line is the file in the last folder
		sort.Slice(gg.Uses, func(i, j int) bool { return loadLess(gg.Uses[i].File, gg.Uses[j].File) })
		rep.GUIDs = append(rep.GUIDs, gg)
	}
	sort.Slice(rep.GUIDs, func(i, j int) bool { return rep.GUIDs[i].Uses[0].File < rep.GUIDs[j].Uses[0].File })
	for i := range rep.GUIDs {
		g := &rep.GUIDs[i]
		var fs []string
		for _, u := range g.Uses {
			fs = append(fs, u.File)
		}
		g.Sec = classifyNames(fs)
		switch g.Sec {
		case guidSame:
			rep.GUIDSame = append(rep.GUIDSame, *g)
		case guidSimilar:
			rep.GUIDSimilar = append(rep.GUIDSimilar, *g)
		default:
			rep.GUIDOther = append(rep.GUIDOther, *g)
		}
	}

	for _, l := range []*[]string{&rep.NotInstalled, &rep.Misnamed, &rep.Deep, &rep.LongPaths, &rep.Junk, &rep.EmptyDirs} {
		sort.Strings(*l)
	}
	buildIndex(rep, files, objNames, objIDs, models)
	rep.Elapsed = time.Since(start).Round(100 * time.Millisecond).String()
	return rep, nil
}

// tileName matches the extra tiles of a multi tile object, such as
// "Car - Career - Police - 1,5", which add nothing for a reader.
var tileName = regexp.MustCompile(`\s-\s\d+\s?,\s?\d+(\s|$)`)

// readModels returns, per file, the model names its objects use (STR# 0x85),
// such as "vehiclePolice". Several objects that share one model share one look.
func readModels(files []*FileRec, ents []Entry) map[int32][]string {
	out := map[int32][]string{}
	sort.Slice(ents, func(i, j int) bool { return ents[i].File < ents[j].File })
	var fh *os.File
	cur := int32(-1)
	for _, e := range ents {
		if e.File != cur {
			if fh != nil {
				fh.Close()
			}
			fh, _ = os.Open(files[e.File].Abs)
			cur = e.File
		}
		if fh == nil {
			continue
		}
		data, err := readResource(fh, e, 0)
		if err != nil {
			continue
		}
		for _, v := range strValues(data) {
			if i := strings.LastIndex(v, "!"); i >= 0 {
				v = v[i+1:] // drop "##0x1C050000!"
			}
			if v == "" || len(out[e.File]) >= 3 {
				continue
			}
			dup := false
			for _, x := range out[e.File] {
				dup = dup || strings.EqualFold(x, v)
			}
			if !dup {
				out[e.File] = append(out[e.File], v)
			}
		}
	}
	if fh != nil {
		fh.Close()
	}
	return out
}

// strValues reads the English (language 1) values of a STR# resource.
func strValues(d []byte) []string {
	if len(d) < 68 {
		return nil
	}
	n := int(binary.LittleEndian.Uint16(d[66:]))
	p := 68
	cs := func() string {
		s := p
		for p < len(d) && d[p] != 0 {
			p++
		}
		v := string(d[s:p])
		p++
		return v
	}
	var out []string
	for i := 0; i < n && p < len(d); i++ {
		lang := d[p]
		p++
		v := cs()
		cs() // description
		if lang == 1 {
			out = append(out, v)
		}
	}
	return out
}

// buildGroup compares the shared resources of one set of files.
func buildGroup(files []*FileRec, runs []resRun) (ConflictGroup, bool) {
	first := runs[0].ents
	g := ConflictGroup{Total: len(runs)}
	idx := make([]int32, len(first))
	for i, e := range first {
		idx[i] = e.File
	}
	// list files in load order, the last one is the likely winner
	sort.Slice(idx, func(i, j int) bool { return files[idx[i]].Order < files[idx[j]].Order })
	sameDup := files[idx[0]].dupGroup != 0
	for _, i := range idx {
		g.Files = append(g.Files, files[i].Rel)
		if files[i].dupGroup != files[idx[0]].dupGroup {
			sameDup = false
		}
	}
	if sameDup {
		return g, false // byte identical files, reported as duplicates instead
	}
	g.Winner = g.Files[len(g.Files)-1]

	handles := map[int32]*os.File{}
	if len(idx) <= 64 {
		for _, i := range idx {
			if fh, err := os.Open(files[i].Abs); err == nil {
				handles[i] = fh
				defer fh.Close()
			}
		}
	}
	readFrom := func(fh *os.File, e Entry) ([]byte, error) {
		data, err := readResource(fh, e, 0)
		if err != nil {
			// damaged compression: compare the stored bytes instead
			raw := make([]byte, e.Size)
			if _, err2 := fh.ReadAt(raw, int64(e.Offset)); err2 != nil {
				return nil, err2
			}
			return raw, nil
		}
		return data, nil
	}
	read := func(e Entry) ([]byte, error) {
		if fh, ok := handles[e.File]; ok {
			return readFrom(fh, e)
		}
		fh, err := os.Open(files[e.File].Abs)
		if err != nil {
			return nil, err
		}
		defer fh.Close()
		return readFrom(fh, e)
	}

	counts := map[uint32]int{}
	behaviourDiff := false
	sort.Slice(runs, func(i, j int) bool {
		a, b := runs[i].ents[0], runs[j].ents[0]
		if a.Type != b.Type {
			return typeName(a.Type) < typeName(b.Type)
		}
		if a.Group != b.Group {
			return a.Group < b.Group
		}
		return a.Inst < b.Inst
	})
	var items []ConflictItem
	for _, r := range runs {
		e0 := r.ents[0]
		counts[e0.Type]++
		same := true
		var ref [20]byte
		name := ""
		for k, e := range r.ents {
			data, err := read(e)
			if err != nil {
				same = false
				continue
			}
			if name == "" && namedTypes[e.Type] && len(data) >= 64 {
				name = cString(data[:64])
			}
			sum := sha1.Sum(data)
			if k == 0 {
				ref = sum
			} else if sum != ref {
				same = false
			}
		}
		if same {
			g.Same++
		} else {
			g.Differ++
			if behaviourTypes[e0.Type] {
				behaviourDiff = true
			}
		}
		id := fmt.Sprintf("group 0x%08X, instance 0x%08X", e0.Group, e0.Inst)
		if e0.InstHi != 0 {
			id = fmt.Sprintf("group 0x%08X, instance 0x%08X%08X", e0.Group, e0.InstHi, e0.Inst)
		}
		items = append(items, ConflictItem{typeName(e0.Type), name, id, same})
	}
	// show differing resources first
	sort.SliceStable(items, func(i, j int) bool { return !items[i].Same && items[j].Same })
	if len(items) > maxItemsPerGroup {
		g.More = len(items) - maxItemsPerGroup
		items = items[:maxItemsPerGroup]
	}
	g.Items = items

	type tc struct {
		n string
		c int
	}
	var tcs []tc
	for t, c := range counts {
		tcs = append(tcs, tc{typeName(t), c})
	}
	sort.Slice(tcs, func(i, j int) bool {
		if tcs[i].c != tcs[j].c {
			return tcs[i].c > tcs[j].c
		}
		return tcs[i].n < tcs[j].n
	})
	var parts []string
	for _, t := range tcs {
		parts = append(parts, fmt.Sprintf("%d %s", t.c, t.n))
	}
	g.TypeCount = strings.Join(parts, ", ")

	switch {
	case g.Differ == 0:
		g.Kind = "redundant"
	case behaviourDiff:
		g.Kind = "mod"
	default:
		g.Kind = "override"
	}
	return g, true
}

func humanBytes(n int64) string {
	switch {
	case n >= 1<<30:
		return fmt.Sprintf("%.2f GB", float64(n)/(1<<30))
	case n >= 1<<20:
		return fmt.Sprintf("%.1f MB", float64(n)/(1<<20))
	case n >= 1<<10:
		return fmt.Sprintf("%.0f KB", float64(n)/(1<<10))
	}
	return fmt.Sprintf("%d bytes", n)
}
~~~~

## dbpf.go

SHA-256: `8d6fd39b9d5f8a49ba212e10d990602b3825f83c2149336b519ff95bf1e3e5e6`

~~~~go
package main

import (
	"encoding/binary"
	"errors"
	"fmt"
	"io"
	"os"
)

// Entry is one resource inside a .package (DBPF) file.
type Entry struct {
	Type, Group, InstHi, Inst uint32
	Offset, Size              uint32
	File                      int32
}

const (
	tDIR  = 0xE86B1EEF
	tBHAV = 0x42484156
	tBCON = 0x42434F4E
	tTTAB = 0x54544142
	tTTAs = 0x54544173
	tOBJD = 0x4F424A44
	tOBJf = 0x4F424A66
	tGLOB = 0x474C4F42
	tSTR  = 0x53545223
	tCTSS = 0x43545353
	tTPRP = 0x54505250
	tTRCN = 0x5452434E
	tSLOT = 0x534C4F54
	tNREF = 0x4E524546
	tUI   = 0x00000000
	tTXTR = 0x1C4A276C
	tTXMT = 0x49596978
	tGMDC = 0xAC4F8687
	tGMND = 0x7BA3838C
	tSHPE = 0xFC6EB1F7
	tCRES = 0xE519C933
	t3IDR = 0xAC506764
	tGZPS = 0xEBCF3E27
	tMMAT = 0x4C697E5A
	tLIFO = 0xED534136
	tANIM = 0xFB00791E
	tBINX = 0x0C560F39
	tXOBJ = 0xCCA8E925
	tXHTN = 0x8C1580B5
	tXSTN = 0x4C158081
	tXTOL = 0x2C1FD8A1
	tXMOL = 0x0C1FE246
	tAGED = 0xAC598EAC
	tCOLL = 0x6C4F359D
	tLxNR = 0xCCCEF852

	groupLocal = 0xFFFFFFFF
)

var typeNames = map[uint32]string{
	tDIR: "DIR", tBHAV: "BHAV", tBCON: "BCON", tTTAB: "TTAB", tTTAs: "TTAs",
	tOBJD: "OBJD", tOBJf: "OBJf", tGLOB: "GLOB", tSTR: "STR#", tCTSS: "CTSS",
	tTPRP: "TPRP", tTRCN: "TRCN", tSLOT: "SLOT", tNREF: "NREF", tUI: "UI",
	tTXTR: "TXTR", tTXMT: "TXMT", tGMDC: "GMDC", tGMND: "GMND", tSHPE: "SHPE",
	tCRES: "CRES", t3IDR: "3IDR", tGZPS: "GZPS", tMMAT: "MMAT", tLIFO: "LIFO",
	tANIM: "ANIM", tBINX: "BINX", tXOBJ: "XOBJ", tXHTN: "XHTN", tXSTN: "XSTN",
	tXTOL: "XTOL", tXMOL: "XMOL", tAGED: "AGED", tCOLL: "COLL", tLxNR: "LxNR",
	0x856DDBAC: "IMG", 0x8C3CE95A: "JPG", 0x0C7E9A76: "JPG", 0x424D505F: "BMP",
	0x4D51F042: "CINE", 0x0C900FDB: "POOL", 0x4DCADB7E: "XFLR", 0xACA8EA06: "XROF",
	0x6C589723: "LOT", 0x2A51171B: "3ARY", 0x7B1ACFCD: "HLS", 0x2026960B: "MP3",
	0x46414D49: "FAMI", 0x4E474248: "NGBH", 0xAACE2EFB: "SDSC", 0xCC364C2A: "SREL",
	0x53494D49: "SIMI", 0x584D544F: "XMTO", 0xC9C81B9B: "LGHT", 0xC9C81BA3: "LGHT",
	0xC9C81BA9: "LGHT", 0xC9C81BAD: "LGHT", 0x4B58975B: "LTTX", 0x50455253: "PERS",
	0x43415453: "CATS", 0x44475250: "DGRP", 0x484F5553: "HOUS", 0x46434E53: "FCNS",
	0x46574156: "FWAV", 0x4E6D6150: "NMAP", 0x4E49443D: "NID", 0x504F5349: "POSI",
	0x54524545: "TREE", 0xCAC4FC40: "SMAP", 0xCB4387A1: "VERT",
}

// Types that drive game behaviour. A differing copy of one of these in two
// files is a real mod conflict.
var behaviourTypes = map[uint32]bool{
	tBHAV: true, tBCON: true, tTTAB: true, tTTAs: true, tOBJD: true, tOBJf: true,
	tGLOB: true, tSTR: true, tCTSS: true, tTPRP: true, tTRCN: true, tSLOT: true,
	tNREF: true, tUI: true,
}

// Types that start with a 64 byte file name.
var namedTypes = map[uint32]bool{
	tBHAV: true, tBCON: true, tTTAB: true, tTTAs: true, tOBJD: true, tOBJf: true,
	tGLOB: true, tSTR: true, tCTSS: true, tTPRP: true, tTRCN: true, tSLOT: true,
	tNREF: true,
}

func typeName(t uint32) string {
	if n, ok := typeNames[t]; ok {
		return n
	}
	return fmt.Sprintf("0x%08X", t)
}

var (
	errNotDBPF   = errors.New("not a package file (missing DBPF signature)")
	errTruncated = errors.New("file is cut short (index points past the end of the file)")
	errEmptyFile = errors.New("file is empty (0 bytes)")
)

type pkgInfo struct {
	Major, Minor uint32
	Entries      []Entry
	BadEntries   int // entries whose data lies outside the file
}

func readIndex(path string, fileIdx int32) (*pkgInfo, error) {
	f, err := os.Open(path)
	if err != nil {
		return nil, err
	}
	defer f.Close()
	st, err := f.Stat()
	if err != nil {
		return nil, err
	}
	fsize := st.Size()
	if fsize == 0 {
		return nil, errEmptyFile
	}
	var h [96]byte
	if _, err := io.ReadFull(f, h[:]); err != nil {
		return nil, errNotDBPF
	}
	if string(h[0:4]) != "DBPF" {
		return nil, errNotDBPF
	}
	le := binary.LittleEndian
	info := &pkgInfo{Major: le.Uint32(h[4:]), Minor: le.Uint32(h[8:])}
	if info.Major != 1 {
		return info, fmt.Errorf("package is for a different game (DBPF version %d.%d, The Sims 2 uses 1.x)", info.Major, info.Minor)
	}
	count := int64(le.Uint32(h[36:]))
	idxOff := int64(le.Uint32(h[40:]))
	idxSize := int64(le.Uint32(h[44:]))
	idxMinor := le.Uint32(h[60:])
	if count == 0 {
		return info, nil
	}
	entLen := int64(20)
	if idxMinor == 2 {
		entLen = 24
	}
	if count*entLen != idxSize {
		switch {
		case count*24 == idxSize:
			entLen = 24
		case count*20 == idxSize:
			entLen = 20
		}
	}
	if idxOff < 96 || idxOff+count*entLen > fsize {
		return info, errTruncated
	}
	buf := make([]byte, count*entLen)
	if _, err := f.ReadAt(buf, idxOff); err != nil {
		return info, errTruncated
	}
	info.Entries = make([]Entry, 0, count)
	for i := int64(0); i < count; i++ {
		b := buf[i*entLen:]
		e := Entry{Type: le.Uint32(b[0:]), Group: le.Uint32(b[4:]), Inst: le.Uint32(b[8:]), File: fileIdx}
		if entLen == 24 {
			e.InstHi = le.Uint32(b[12:])
			e.Offset = le.Uint32(b[16:])
			e.Size = le.Uint32(b[20:])
		} else {
			e.Offset = le.Uint32(b[12:])
			e.Size = le.Uint32(b[16:])
		}
		if int64(e.Offset)+int64(e.Size) > fsize {
			info.BadEntries++
			continue
		}
		info.Entries = append(info.Entries, e)
	}
	return info, nil
}

// readResource returns the (decompressed) bytes of a resource. If limit > 0
// only about that many bytes are produced, which is enough for names and ids.
func readResource(f *os.File, e Entry, limit int) ([]byte, error) {
	n := int(e.Size)
	raw := make([]byte, n)
	if _, err := f.ReadAt(raw, int64(e.Offset)); err != nil {
		return nil, err
	}
	if n > 9 && raw[4] == 0x10 && raw[5] == 0xFB && binary.LittleEndian.Uint32(raw[0:]) == e.Size {
		return qfsDecompress(raw, limit)
	}
	if limit > 0 && len(raw) > limit {
		raw = raw[:limit]
	}
	return raw, nil
}

// qfsDecompress expands the RefPack/QFS stream used inside Sims 2 packages.
func qfsDecompress(src []byte, limit int) (out []byte, err error) {
	defer func() {
		if r := recover(); r != nil {
			err = errors.New("damaged compressed data")
		}
	}()
	full := int(src[6])<<16 | int(src[7])<<8 | int(src[8])
	want := full
	if limit > 0 && limit < want {
		want = limit
	}
	out = make([]byte, 0, full)
	p := 9
	for p < len(src) && len(out) < want {
		b0 := int(src[p])
		var plain, cnt, off int
		switch {
		case b0 < 0x80:
			b1 := int(src[p+1])
			plain = b0 & 3
			cnt = ((b0 & 0x1C) >> 2) + 3
			off = ((b0 & 0x60) << 3) + b1 + 1
			p += 2
		case b0 < 0xC0:
			b1, b2 := int(src[p+1]), int(src[p+2])
			plain = (b1 >> 6) & 3
			cnt = (b0 & 0x3F) + 4
			off = ((b1 & 0x3F) << 8) + b2 + 1
			p += 3
		case b0 < 0xE0:
			b1, b2, b3 := int(src[p+1]), int(src[p+2]), int(src[p+3])
			plain = b0 & 3
			cnt = ((b0 & 0x0C) << 6) + b3 + 5
			off = ((b0 & 0x10) << 12) + (b1 << 8) + b2 + 1
			p += 4
		case b0 < 0xFC:
			plain = ((b0 & 0x1F) << 2) + 4
			p++
		default:
			plain = b0 & 3
			p++
		}
		out = append(out, src[p:p+plain]...)
		p += plain
		if cnt > 0 {
			start := len(out) - off
			for i := 0; i < cnt; i++ {
				out = append(out, out[start+i])
			}
		}
		if b0 >= 0xFC {
			break
		}
	}
	if limit <= 0 && len(out) != full {
		return out, errors.New("damaged compressed data")
	}
	return out, nil
}

func cString(b []byte) string {
	for i, c := range b {
		if c == 0 {
			b = b[:i]
			break
		}
	}
	// keep printable ASCII only, names are plain text
	out := make([]byte, 0, len(b))
	for _, c := range b {
		if c >= 32 && c < 127 {
			out = append(out, c)
		}
	}
	return string(out)
}
~~~~

## names.go

SHA-256: `5592aef1acd07a4813b5daf62df5f8d4164fc45c669f5dd1bcc3a556648aa8b3`

~~~~go
package main

import (
	"path"
	"strings"
)

// How alike the file names in one "same object ID" group are.
const (
	guidSame    = "guidsame" // every file has exactly the same name
	guidSimilar = "guidsim"  // related names: a version, a fix, a copy
	guidOther   = "guidoth"  // names that have nothing in common
)

var nameNoise = map[string]bool{"copy": true, "copia": true, "of": true, "de": true, "new": true, "old": true,
	"fix": true, "fixed": true, "final": true, "updated": true, "update": true, "v": true, "version": true,
	"mesh": true, "package": true, "the": true, "by": true}

// nameWords splits a file name into lower case words, dropping numbers,
// version marks and other noise so "Sim Blender v1" and "Sim Blender" match.
func nameWords(file string) []string {
	base := strings.ToLower(path.Base(file))
	for strings.HasSuffix(base, ".package") {
		base = strings.TrimSuffix(base, ".package")
	}
	var b strings.Builder
	var prev rune
	for _, r := range path.Base(file)[:len(base)] {
		lower := r >= 'a' && r <= 'z'
		upper := r >= 'A' && r <= 'Z'
		switch {
		case upper && prev >= 'a' && prev <= 'z':
			b.WriteByte(' ') // camelCase boundary
			b.WriteRune(r + 32)
		case upper:
			b.WriteRune(r + 32)
		case lower:
			b.WriteRune(r)
		case r > 127:
			b.WriteRune(r)
		default:
			b.WriteByte(' ') // digits and punctuation separate words
		}
		prev = r
	}
	var out []string
	for _, w := range strings.Fields(b.String()) {
		if len(w) < 2 && w[0] < 128 || nameNoise[w] {
			continue
		}
		out = append(out, w)
	}
	return out
}

// similarNames reports whether two file names look like the same download.
func similarNames(a, b string) bool {
	wa, wb := nameWords(a), nameWords(b)
	if len(wa) == 0 || len(wb) == 0 {
		return false
	}
	ja, jb := strings.Join(wa, ""), strings.Join(wb, "")
	if ja == jb {
		return true
	}
	short, long := ja, jb
	if len(short) > len(long) {
		short, long = long, short
	}
	if len(short) >= 5 && len(short)*10 >= len(long)*4 && strings.Contains(long, short) {
		return true
	}
	// shared beginning, as in "coat_AM" and "coat_AM_SmoothHands"
	n := 0
	for n < len(short) && short[n] == long[n] {
		n++
	}
	if n >= 6 && n*10 >= len(short)*6 {
		return true
	}
	// shared words
	set := map[string]bool{}
	for _, w := range wa {
		set[w] = true
	}
	common, union := 0, len(set)
	seen := map[string]bool{}
	for _, w := range wb {
		if seen[w] {
			continue
		}
		seen[w] = true
		if set[w] {
			common++
		} else {
			union++
		}
	}
	return common >= 2 && common*2 >= union
}

// classifyNames sorts one group of files into same, similar or different names.
func classifyNames(files []string) string {
	same := true
	first := strings.ToLower(path.Base(files[0]))
	for _, f := range files[1:] {
		if strings.ToLower(path.Base(f)) != first {
			same = false
		}
	}
	if same {
		return guidSame
	}
	// similar when every file is like at least one other file in the group
	for i, a := range files {
		ok := false
		for j, b := range files {
			if i != j && (strings.EqualFold(path.Base(a), path.Base(b)) || similarNames(a, b)) {
				ok = true
				break
			}
		}
		if !ok {
			return guidOther
		}
	}
	return guidSimilar
}
~~~~

## index.go

SHA-256: `52461ad4ee254e09dd45f61b6aeb36b290b14f67cb552f3c00b30dedee839dd8`

~~~~go
package main

import "strings"

// Find is one scan finding attached to a file, used by the
// "What caused this?" helper inside the report.
type Find struct {
	S string   `json:"s"`           // report section id
	W string   `json:"w,omitempty"` // "win" or "lose" for conflicts
	O []string `json:"o,omitempty"` // the other files involved
	T string   `json:"t,omitempty"` // extra detail
	N int      `json:"n,omitempty"` // shared pieces
	D int      `json:"d,omitempty"` // of which different
	C string   `json:"c,omitempty"` // piece types, e.g. "3 BHAV, 1 BCON"
	I []string `json:"i,omitempty"` // names of some shared pieces
}

// FileIdx is one searchable file in the report.
type FileIdx struct {
	P string   `json:"p"`
	S int64    `json:"s"`           // file size in bytes
	R int      `json:"r"`           // items (resources) inside
	O []string `json:"o,omitempty"` // object names inside the package
	I []string `json:"i,omitempty"` // objects with their IDs, e.g. "Car - Career - Police (0xCD08624E)"
	M []string `json:"m,omitempty"` // model names the objects use, e.g. "vehiclePolice"
	F []Find   `json:"f,omitempty"`
}

const maxOthers = 25

func others(all []string, self string) []string {
	var out []string
	for _, f := range all {
		if f != self {
			out = append(out, f)
		}
	}
	if len(out) > maxOthers {
		out = out[:maxOthers]
	}
	return out
}

func buildIndex(rep *Report, files []*FileRec, objNames, objIDs, models map[int32][]string) {
	finds := map[string][]Find{}
	add := func(p string, f Find) { finds[p] = append(finds[p], f) }

	for _, p := range rep.Broken {
		add(p.File, Find{S: "broken", T: p.Reason})
	}
	for _, p := range rep.Damaged {
		add(p.File, Find{S: "damaged", T: p.Reason})
	}
	for _, p := range rep.EmptyPkgs {
		add(p.File, Find{S: "empty", T: p.Reason})
	}
	for _, p := range rep.WrongGame {
		add(p.File, Find{S: "wrong", T: p.Reason})
	}
	conf := func(sec string, groups []ConflictGroup) {
		for _, g := range groups {
			var names []string
			for _, it := range g.Items {
				if it.Name != "" && len(names) < 6 {
					names = append(names, it.Type+" "+it.Name)
				}
			}
			for _, f := range g.Files {
				fd := Find{S: sec, O: others(g.Files, f), N: g.Total, D: g.Differ, C: g.TypeCount, I: names}
				if sec != "red" {
					if f == g.Winner {
						fd.W = "win"
					} else {
						fd.W = "lose"
						fd.T = g.Winner
					}
				}
				add(f, fd)
			}
		}
	}
	conf("mods", rep.ModConflicts)
	conf("over", rep.Overrides)
	conf("red", rep.Redundant)
	for _, g := range rep.GUIDs {
		var fs []string
		for _, u := range g.Uses {
			fs = append(fs, u.File)
		}
		for _, f := range fs {
			add(f, Find{S: g.Sec, O: others(fs, f)})
		}
	}
	for _, g := range rep.DupFiles {
		for _, f := range g.Files {
			add(f, Find{S: "dups", O: others(g.Files, f)})
		}
	}
	for _, g := range rep.SameName {
		var fs []string
		for _, f := range g.Files {
			if i := strings.Index(f, "  ("); i > 0 {
				f = f[:i]
			}
			fs = append(fs, f)
		}
		for _, f := range fs {
			add(f, Find{S: "names", O: others(fs, f)})
		}
	}
	for _, f := range rep.Deep {
		add(f, Find{S: "deep"})
	}
	for _, f := range rep.LongPaths {
		add(f, Find{S: "deep", T: "long"})
	}
	isPkg := map[string]bool{}
	for _, f := range files {
		isPkg[f.Rel] = true
	}
	var extra []string
	for _, f := range rep.NotInstalled {
		add(f, Find{S: "notinst"})
		extra = append(extra, f)
	}
	for _, f := range rep.Misnamed {
		add(f, Find{S: "mis"})
		if !isPkg[f] {
			extra = append(extra, f)
		}
	}

	rep.Index = make([]FileIdx, 0, len(files)+len(extra))
	for i, f := range files {
		rep.Index = append(rep.Index, FileIdx{P: f.Rel, S: f.Size, R: f.Resources, O: objNames[int32(i)], I: objIDs[int32(i)], M: models[int32(i)], F: finds[f.Rel]})
	}
	for _, p := range extra {
		rep.Index = append(rep.Index, FileIdx{P: p, R: -1, F: finds[p]})
	}
}
~~~~

## report.go

SHA-256: `b042611febe24247b97e3da0eacd1f7ec2fefe8c70aa6c344ddd4fb2fe65b46f`

~~~~go
package main

import (
	"bytes"
	"html/template"
)

const maxShown = 1500

var funcs = template.FuncMap{
	"bytes": humanBytes,
	"fonts": func() template.CSS { return fontFaces },
	"logo":  func() template.URL { return logoURL },
	"icon":  func() template.URL { return iconURL },
	"last":  func(i, n int) bool { return i == n-1 },
	"capG": func(g []ConflictGroup) []ConflictGroup {
		if len(g) > maxShown {
			return g[:maxShown]
		}
		return g
	},
	"capS": func(s []string) []string {
		if len(s) > maxShown {
			return s[:maxShown]
		}
		return s
	},
	"over": func(n int) int {
		if n > maxShown {
			return n - maxShown
		}
		return 0
	},
	"dict": func(kv ...any) map[string]any {
		m := map[string]any{}
		for i := 0; i+1 < len(kv); i += 2 {
			m[kv[i].(string)] = kv[i+1]
		}
		return m
	},
	"len2": func(a, b []string) int { return len(a) + len(b) },
	// how many findings each screen holds, for the buttons
	"gsoc": func(r *Report) int {
		return len(r.Broken) + len(r.Damaged) + len(r.EmptyPkgs) + len(r.WrongGame) + len(r.NotInstalled) + len(r.Misnamed) + len(r.Deep) + len(r.LongPaths) + len(r.Junk) + len(r.EmptyDirs)
	},
	"gsocred": func(r *Report) int { return len(r.Broken) + len(r.Damaged) + len(r.EmptyPkgs) + len(r.WrongGame) },
	"gcru":    func(r *Report) int { return len(r.ModConflicts) + len(r.GUIDs) + len(r.Overrides) },
	"gcrured": func(r *Report) int { return len(r.ModConflicts) + len(r.GUIDs) },
	"gdag":    func(r *Report) int { return len(r.DupFiles) + len(r.SameName) + len(r.Redundant) },
	"len3":    func(a, b, c []string) int { return len(a) + len(b) + len(c) },
	"issues": func(r *Report) int {
		return len(r.Broken) + len(r.WrongGame) + len(r.Damaged) + len(r.EmptyPkgs) + len(r.ModConflicts) + len(r.GUIDs) + len(r.Overrides)
	},
}

func render(r *Report) ([]byte, error) {
	t, err := template.New("r").Funcs(funcs).Parse(reportTmpl)
	if err != nil {
		return nil, err
	}
	if t, err = t.Parse(askTmpl); err != nil {
		return nil, err
	}
	if t, err = t.Parse(liveTmpl); err != nil {
		return nil, err
	}
	if t, err = t.Parse(confTmpl); err != nil {
		return nil, err
	}
	if t, err = t.Parse(i18nTmpl); err != nil {
		return nil, err
	}
	var b bytes.Buffer
	if err := t.Execute(&b, r); err != nil {
		return nil, err
	}
	return b.Bytes(), nil
}

const reportTmpl = `<!DOCTYPE html>
<html lang="en"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Grim Sweeper</title>
<link rel="icon" type="image/png" href="{{icon}}">
{{template "i18nhead" .}}
<style>
:root{--bg:#212121;--card:#2a2a2a;--ink:#f6fcfd;--muted:#b4babb;--line:#3c3c3c;
--red:#e70000;--pink:#ffc1d7;--accent:#ffc1d7;--amber:#ffc1d7;--blue:#ffc1d7;--grey:#4a4a4a;--chip:#353535;--dark:#212121;
--body:"GS Civet","Arial Narrow","Segoe UI",system-ui,sans-serif;--title:"GS Engravers","Old English Text MT",Georgia,serif;--mono:var(--body);color-scheme:dark}
{{fonts}}
*{box-sizing:border-box}
::selection{background:var(--red);color:var(--ink)}
body{margin:0;background:var(--bg);color:var(--ink);font:17px/1.5 var(--body);letter-spacing:.01em}
button,input,textarea,select{font-family:var(--body)}
a{color:var(--pink)}
.wrap{max-width:1000px;margin:0 auto;padding:26px 18px 80px}
.hero{display:flex;align-items:center;gap:20px;padding:0 0 18px;margin:0 0 22px;border-bottom:4px solid var(--red)}
.hero img{width:118px;height:118px;flex:none;filter:drop-shadow(0 4px 14px rgba(231,0,0,.35))}
h1{font:400 52px/1.05 var(--title);margin:0;color:var(--ink);letter-spacing:0}
.h1s{display:block;font:500 17px/1.3 var(--body);color:var(--pink);margin:8px 0 0;letter-spacing:.06em;text-transform:uppercase}
.sub{color:var(--muted);margin:0 0 20px;word-break:break-all}
.tiles{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:10px;margin-bottom:18px}
.tile{background:var(--card);border:1px solid var(--line);border-top:3px solid var(--red);border-radius:12px;padding:12px 14px}
.tile b{display:block;font-size:30px;line-height:1.15;color:var(--pink);font-weight:500}
.tile span{color:var(--muted);font-size:15px}
nav{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:6px 6px;margin-bottom:16px}
nav a{display:flex;justify-content:space-between;gap:12px;padding:6px 10px;border-radius:8px;color:var(--ink);text-decoration:none}
nav a:hover{background:var(--chip)}
nav a.zero{color:var(--muted)}
.n{font-weight:600;border-radius:99px;padding:0 10px;font-size:14px;line-height:23px;color:var(--ink);white-space:nowrap;border:1px solid transparent;font-family:var(--body)}
.n.red{background:var(--red)}
.n.amber{background:var(--pink);color:var(--dark)}
.n.blue{background:transparent;border-color:var(--pink);color:var(--pink)}
.n.grey{background:var(--grey)}
.n.ok{background:transparent;border-color:var(--line);color:var(--muted)}
#q{width:100%;padding:11px 14px;border-radius:10px;border:1px solid var(--line);background:var(--card);color:var(--ink);font-size:17px;margin-bottom:22px}
#q:focus,input[type=text]:focus,textarea:focus{outline:2px solid var(--red);outline-offset:1px}
section{margin:0 0 30px}
h2{font:400 27px/1.2 var(--title);margin:0 0 6px;display:flex;align-items:center;gap:10px;flex-wrap:wrap;letter-spacing:0}
.why{color:var(--muted);margin:0 0 4px}
.do{margin:0 0 12px}
.do b{color:var(--pink)}
.item{background:var(--card);border:1px solid var(--line);border-radius:10px;margin:0 0 8px;padding:10px 14px}
details.item>summary{cursor:pointer;list-style:none;font-weight:600}
details.item>summary::-webkit-details-marker{display:none}
details.item>summary:before{content:"+";display:inline-block;width:16px;color:var(--red);font-weight:700}
details.item[open]>summary:before{content:"\2013"}
.f{font-family:var(--mono);font-size:15px;word-break:break-all;margin:3px 0}
.f.win{color:var(--pink);font-weight:600}
.tag{display:inline-block;background:var(--chip);border-radius:6px;padding:0 7px;font-size:13px;margin-left:6px;color:var(--muted);font-weight:500}
.meta{color:var(--muted);font-size:15px;margin:6px 0 2px}
table{border-collapse:collapse;width:100%;margin-top:6px;font-size:14px}
td{padding:3px 8px 3px 0;border-top:1px solid var(--line);vertical-align:top}
td.t{font-weight:600;white-space:nowrap}
td.id{font-family:var(--mono);color:var(--muted)}
.diff{color:var(--red);font-weight:700}.same{color:var(--muted)}
.tag.diff{background:var(--red);color:var(--ink)}
.none{color:var(--pink);font-weight:600}
.note{color:var(--muted);font-size:15px}
.note a.jump{color:var(--pink)}
.bar{display:flex;flex-wrap:wrap;align-items:center;gap:14px;margin:-10px 0 22px;font-size:15px;color:var(--muted)}
.bar label{cursor:pointer;display:flex;align-items:center;gap:6px}
.bar button{border:1px solid var(--line);background:var(--card);color:var(--ink);border-radius:8px;padding:5px 11px;font-size:14px;cursor:pointer}
.bar button:hover{border-color:var(--pink)}
#prog{font-weight:600;color:var(--pink)}
.rv{float:right;display:flex;align-items:center;gap:6px;font-size:14px;font-weight:500;color:var(--muted);cursor:pointer;margin-left:10px;user-select:none}
.rv input,.bar input{width:17px;height:17px;accent-color:var(--red);cursor:pointer}
.item.done{opacity:.45}
.item.done .f{text-decoration:line-through}
body.hidedone .item.done{display:none!important}
section>h2{cursor:pointer;user-select:none}
section>h2:before{content:"";flex:none;width:0;height:0;border-left:6px solid transparent;border-right:6px solid transparent;border-top:8px solid var(--red);transition:transform .15s}
section.shut>h2:before{transform:rotate(-90deg)}
section.shut>*:not(h2){display:none!important}
section.shut{margin-bottom:12px}
.sc{font:500 14px var(--body);color:var(--muted)}
.grp{margin:40px 0 16px;padding:14px 0 0;border-top:3px solid var(--red)}
.grp.first{margin:6px 0 6px;padding:0;border:0}
.grp b{font:400 38px/1.15 var(--title);display:block;color:var(--red);font-weight:400}
.grp.first b{font-size:30px}
.grp span{color:var(--pink)}
.navg{padding:10px 10px 0;font:400 22px/1.2 var(--title);color:var(--red)}
{{template "i18ncss"}}{{template "askcss"}}{{template "confcss"}}{{template "livecss"}}
.quitbtn{align-self:flex-start;margin-left:10px;border:1px solid var(--line);background:var(--card);color:var(--ink);border-radius:8px;padding:6px 12px;font:500 15px var(--body);cursor:pointer}
.quitbtn:hover{border-color:var(--red);color:#ffffff;background:var(--red)}
.closed{font:400 30px/1.3 var(--title);text-align:center;margin:30vh 0 0}
.tabs{position:sticky;top:0;z-index:20;display:flex;flex-wrap:wrap;gap:5px;padding:10px 0;margin:-8px 0 18px;background:var(--bg);border-bottom:1px solid var(--line)}
.tabs button{display:flex;align-items:center;gap:8px;border:1px solid var(--line);background:var(--card);color:var(--ink);border-radius:10px;padding:6px 10px;font:500 14px var(--body);cursor:pointer}
.tabs button:hover{border-color:var(--pink)}
.tabs button.on{background:var(--red);border-color:var(--red);color:var(--ink)}
.tabs button.on .n.ok{color:var(--ink);border-color:rgba(255,255,255,.5)}
.tabs button.on .n.red{background:var(--dark);color:var(--ink)}
.tabs .n{font-size:13px;line-height:20px;padding:0 8px}
.view{display:none}
.view.on{display:block}
.tools{display:none}
body.v-social .tools,body.v-crumple .tools,body.v-dagdag .tools{display:block}
.pick{font:400 26px var(--title);margin:4px 0 12px}
.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(290px,1fr));gap:14px}
.hcard{background:var(--card);border:1px solid var(--line);border-top:4px solid var(--red);border-radius:14px;overflow:hidden;display:flex;flex-direction:column}
.hcard.small{border-top-color:var(--pink)}
.hhead{display:grid;grid-template-columns:1fr auto;gap:4px 12px;align-items:start;text-align:left;width:100%;border:0;background:transparent;color:var(--ink);padding:16px 18px 12px;cursor:pointer;font:inherit}
.hhead:hover{background:var(--chip)}
.hhead b{font:400 28px/1.1 var(--title);color:var(--red);grid-column:1}
.hcard.small .hhead b{color:var(--ink)}
.hhead span:not(.n){grid-column:1;color:var(--pink);font-size:15px;line-height:1.4}
.hhead .n{grid-column:2;grid-row:1}
.hcard nav{border:0;border-top:1px solid var(--line);border-radius:0;margin:0;padding:6px 8px 8px;background:transparent}
.hcard nav a{font-size:17px;padding:6px 10px;align-items:center}
.hcard nav a.zero{color:#c9cecf}
.hcard nav .n{font-size:15px;line-height:24px}
/* boxes inside the screens: white, black text, red kept */
.secbody{background:#ffffff;border-radius:12px;padding:14px 16px 8px;margin:4px 0 0}
.secbody>.why{margin-top:0}
.secbody .item{border-color:#e2e2e2}
.secbody .do b{color:var(--red)}
.secbody .none{color:var(--dark);font-weight:600;margin:4px 0 8px}
.secbody .note a.jump{color:var(--red)}
.secbody,.item,.folder,.ask{--ink:#212121;--muted:#5a5a5a;--line:#e2e2e2;--card:#ffffff;--chip:#efefef;--bg:#f6f6f6;background:#ffffff;color:#212121;border-color:#ffffff}
.ask{border-left-color:var(--red)}
.folder{border-left-color:var(--pink)}
.item .f.win{color:var(--red)}
.item .tag.diff,.item .mvtag,.folder .mvtag,.bulk .mv.keep,.ask button.go{color:#ffffff}
.item .mvtag.good{color:var(--dark)}
.item .staytag{color:var(--dark);border-color:var(--pink);background:#fff0f5}
.f.moved .mv{border-color:var(--red);color:var(--red)}
.mverr,#tmsg.bad,.bulk .note.bad{color:#c40000!important}
#troot{color:var(--red)}
.how b,.cause a{color:var(--red)}
.folder input[type=text]{background:#f6f6f6!important;color:#212121!important;border-color:#d0d0d0!important}
.mv:hover,.live button:hover,.ask button:hover{border-color:var(--red)}
#bsug button:hover{background:#ffe8f0}
.item.done{opacity:.55}
.secbody,.item,.folder,.ask{color-scheme:light}
/* home cards: white boxes, black and red text */
.hcard{background:#ffffff;border-color:#ffffff;border-top-color:var(--red);color:var(--dark)}
.hcard.small{border-top-color:var(--pink)}
.hhead{color:var(--dark)}
.hhead:hover,.hcard nav a:hover{background:#ffe8f0}
.hcard .hhead b{color:var(--red)}
.hcard.small .hhead b{color:var(--dark)}
.hhead span:not(.n){color:#3a3a3a}
.hcard nav{border-top-color:#e4e4e4}
.hcard nav a{color:var(--dark)}
.hcard nav a.zero{color:#7a7a7a}
.hcard .n.blue{background:#ffffff;border-color:var(--pink);color:var(--dark)}
.hcard .n.ok{background:#ffffff;border-color:#d4d4d4;color:#7a7a7a}
.hcard .n.amber{color:var(--dark)}
footer{margin-top:30px;color:var(--muted);font-size:14px;border-top:1px solid var(--line);padding-top:14px}
</style></head><body><div class="wrap">
<header class="hero"><img src="{{logo}}" alt="Grim Sweeper logo"><div><h1>Grim Sweeper</h1><span class="h1s">a Downloads checker for The Sims 2</span></div>{{template "i18nhtml"}}{{if .Live}}<button type="button" id="gsquit" class="quitbtn">Close Grim Sweeper</button>{{end}}</header>
{{define "badge"}}<span class="n {{if .n}}{{.c}}{{else}}ok{{end}}">{{.n}}</span>{{end}}
<div class="tabs" id="tabs">
<button type="button" data-v="home">Sul Sul Scanner</button>
<button type="button" data-v="social">Social Worker {{template "badge" dict "n" (gsoc .) "c" (or (and (gsocred .) "red") "blue")}}</button>
<button type="button" data-v="crumple">Mrs. Crumplebottom's Disapprovals {{template "badge" dict "n" (gcru .) "c" (or (and (gcrured .) "red") "amber")}}</button>
<button type="button" data-v="dagdag">Dag Dag Duplicates {{template "badge" dict "n" (gdag .) "c" "amber"}}</button>
<button type="button" data-v="repo">The Repo Man</button>
<button type="button" data-v="boo">Boobasnot?</button>
<button type="button" data-v="ask">Wabadebadoo?</button>
</div>

<div class="view" id="v-home">
<div class="grp first"><b>Sul Sul Scanner</b><span>Sul sul! Here is what I found in your Downloads.</span></div>
<p class="sub">{{.Root}}<br>Checked on {{.When}} in {{.Elapsed}}. The scan itself changes nothing.</p>

<div class="tiles">
<div class="tile"><b>{{.Packages}}</b><span>package files</span></div>
<div class="tile"><b>{{bytes .TotalBytes}}</b><span>total size</span></div>
<div class="tile"><b>{{.Folders}}</b><span>folders</span></div>
<div class="tile"><b>{{.Resources}}</b><span>resources inside them</span></div>
<div class="tile"><b>{{issues .}}</b><span>things worth a look</span></div>
</div>

<p class="pick">Choose where to start:</p>
{{define "nav"}}<a href="#{{.id}}"{{if not .n}} class="zero"{{end}}><span>{{.t}}</span><span class="n {{if .n}}{{.c}}{{else}}ok{{end}}">{{.n}}</span></a>{{end}}
<div class="cards">
<div class="hcard"><button type="button" class="hhead" data-v="social"><b>Social Worker</b><span>Files nobody is looking after: broken, unread or left behind.</span>{{template "badge" dict "n" (gsoc .) "c" (or (and (gsocred .) "red") "blue")}}</button>
<nav>
{{template "nav" dict "id" "broken" "t" "Broken or unreadable files" "n" (len .Broken) "c" "red"}}
{{template "nav" dict "id" "damaged" "t" "Files cut short" "n" (len .Damaged) "c" "red"}}
{{template "nav" dict "id" "empty" "t" "Empty packages" "n" (len .EmptyPkgs) "c" "red"}}
{{template "nav" dict "id" "wrong" "t" "Files made for another game" "n" (len .WrongGame) "c" "red"}}
{{template "nav" dict "id" "notinst" "t" "Not installed yet" "n" (len .NotInstalled) "c" "blue"}}
{{template "nav" dict "id" "mis" "t" "Switched off or misnamed" "n" (len .Misnamed) "c" "blue"}}
{{template "nav" dict "id" "deep" "t" "Buried too deep or path too long" "n" (len2 .Deep .LongPaths) "c" "blue"}}
{{template "nav" dict "id" "tidy" "t" "Tidy up" "n" (len2 .Junk .EmptyDirs) "c" "grey"}}
</nav></div>
<div class="hcard"><button type="button" class="hhead" data-v="crumple"><b>Mrs. Crumplebottom's Disapprovals</b><span>Mods and content that cannot behave together. She has noticed.</span>{{template "badge" dict "n" (gcru .) "c" (or (and (gcrured .) "red") "amber")}}</button>
<nav>
{{template "nav" dict "id" "mods" "t" "Mod conflicts" "n" (len .ModConflicts) "c" "red"}}
{{template "nav" dict "id" "guidsame" "t" "Same ID, same file name" "n" (len .GUIDSame) "c" "red"}}
{{template "nav" dict "id" "guidsim" "t" "Same ID, similar file names" "n" (len .GUIDSimilar) "c" "red"}}
{{if .GUIDOther}}{{template "nav" dict "id" "guidoth" "t" "Same ID, different file names" "n" (len .GUIDOther) "c" "red"}}
{{end}}{{template "nav" dict "id" "over" "t" "Content replaced by another file" "n" (len .Overrides) "c" "amber"}}
</nav></div>
<div class="hcard"><button type="button" class="hhead" data-v="dagdag"><b>Dag Dag Duplicates</b><span>Time to say goodbye to the extra copies.</span>{{template "badge" dict "n" (gdag .) "c" "amber"}}</button>
<nav>
{{template "nav" dict "id" "dups" "t" "Identical files" "n" (len .DupFiles) "c" "amber"}}
{{template "nav" dict "id" "names" "t" "Same file name, different content" "n" (len .SameName) "c" "amber"}}
{{template "nav" dict "id" "red" "t" "Shared pieces that are identical" "n" (len .Redundant) "c" "blue"}}
</nav></div>
<div class="hcard small"><button type="button" class="hhead" data-v="repo"><b>The Repo Man</b><span>He takes a mod away for testing. Unlike the real one, he brings it back.</span></button></div>
<div class="hcard small"><button type="button" class="hhead" data-v="boo"><b>Boobasnot?</b><span>Does this conflict with... Paste the name of a mod to see if another file edits the same thing.</span></button></div>
<div class="hcard small"><button type="button" class="hhead" data-v="ask"><b>Wabadebadoo?</b><span>Something is on fire in your game? Describe it and take the problem to an AI chat.</span></button></div>
</div>
</div>

<div class="view" id="v-repo">{{template "livehtml" .}}</div>
<div class="view" id="v-boo">{{template "confhtml" .}}</div>

<div class="tools" id="tools">
<input id="q" type="search" placeholder="Filter by file or folder name...">
<div class="bar"><span id="prog"></span><label><input type="checkbox" id="hide"> Hide reviewed</label><button id="reset" type="button">Clear all checks</button><button id="shutall" type="button">Collapse all</button><button id="openall" type="button">Expand all</button><span id="nosave" hidden>Your browser is not saving checks for this file, they will reset when you close it.</span></div>
</div>

{{define "probs"}}{{range .}}<div class="item"><div class="f">{{.File}}</div><div class="meta">{{.Reason}}</div></div>{{end}}{{end}}
{{define "list"}}{{range capS .}}<div class="item"><div class="f">{{.}}</div></div>{{end}}{{if over (len .)}}<p class="note">And {{over (len .)}} more not shown.</p>{{end}}{{end}}
{{define "groups"}}{{range capG .}}<details class="item"><summary>{{len .Files}} files share {{.Total}} {{if eq .Total 1}}piece{{else}}pieces{{end}}<span class="tag">{{.TypeCount}}</span>{{if .Differ}}<span class="tag diff">{{.Differ}} different</span>{{end}}</summary>
{{$n := len .Files}}{{$k := .Kind}}{{range $i, $f := .Files}}<div class="f{{if and (last $i $n) (ne $k "redundant")}} win{{end}}" data-p="{{$f}}">{{$f}}{{if and (last $i $n) (ne $k "redundant")}}<span class="tag">loads last, likely wins</span>{{end}}</div>{{end}}
<table>{{range .Items}}<tr><td class="t">{{.Type}}</td><td>{{.Name}}</td><td class="id">{{.ID}}</td><td class="{{if .Same}}same{{else}}diff{{end}}">{{if .Same}}identical{{else}}different{{end}}</td></tr>{{end}}</table>
{{if .More}}<p class="note">And {{.More}} more shared pieces.</p>{{end}}</details>{{end}}{{if over (len .)}}<p class="note">And {{over (len .)}} more groups not shown.</p>{{end}}{{end}}
{{define "clear"}}<p class="none">Nothing found. All clear here.</p>{{end}}

<div class="view" id="v-social">
<div class="grp" id="g-social"><b>Social Worker</b><span>Files nobody is looking after: broken, unread or left behind.</span></div>

<section id="broken"><h2>Broken or unreadable files <span class="n {{if .Broken}}red{{else}}ok{{end}}">{{len .Broken}}</span></h2>
<p class="why">These are not valid package files. The game cannot use them, and a broken file can slow loading or cause crashes.</p>
{{if .Broken}}<p class="do"><b>What to do:</b> remove them and download a fresh copy.</p>{{template "probs" .Broken}}{{else}}{{template "clear"}}{{end}}</section>

<section id="damaged"><h2>Files cut short <span class="n {{if .Damaged}}red{{else}}ok{{end}}">{{len .Damaged}}</span></h2>
<p class="why">Part of the file is missing, usually from an interrupted download or a bad unzip.</p>
{{if .Damaged}}<p class="do"><b>What to do:</b> download these again.</p>{{template "probs" .Damaged}}{{else}}{{template "clear"}}{{end}}</section>

<section id="empty"><h2>Empty packages <span class="n {{if .EmptyPkgs}}red{{else}}ok{{end}}">{{len .EmptyPkgs}}</span></h2>
<p class="why">These look like normal package files, but there is nothing inside them. The game opens them, finds nothing to use, and carries on without a word, so whatever you installed them for (a default replacement, an object, a mod) never shows up. This usually means a download failed, an archive did not unzip properly, or the file was saved while empty.</p>
{{if .EmptyPkgs}}<p class="do"><b>What to do:</b> download these again from the creator's page. Objects and replacements are usually tens of KB or more, so a new copy of only a few hundred bytes is empty too. In that case unzip the download first or try another browser.{{if .Live}} The Move buttons put the empty files in <span class="f" style="display:inline">{{.EmptyRoot}}</span>, in the same folders they had in Downloads, and you can put them back at any time.{{end}}</p>
{{range .EmptyPkgs}}<div class="item"><div class="f" data-e="{{.File}}">{{.File}}</div><div class="meta">{{.Reason}}</div></div>{{end}}{{else}}{{template "clear"}}{{end}}</section>

<section id="wrong"><h2>Files made for another game <span class="n {{if .WrongGame}}red{{else}}ok{{end}}">{{len .WrongGame}}</span></h2>
<p class="why">Sims 3 and Sims 4 also use .package files, but The Sims 2 cannot read them.</p>
{{if .WrongGame}}<p class="do"><b>What to do:</b> move these out of your Sims 2 Downloads folder.</p>{{template "probs" .WrongGame}}{{else}}{{template "clear"}}{{end}}</section>

<section id="notinst"><h2>Not installed yet <span class="n {{if .NotInstalled}}blue{{else}}ok{{end}}">{{len .NotInstalled}}</span></h2>
<p class="why">Zip, rar, 7z and Sims2Pack files do nothing while they sit in Downloads.</p>
{{if .NotInstalled}}<p class="do"><b>What to do:</b> unzip them, or install Sims2Pack files with the Clean Installer, then remove the archive.{{if .Live}} The Unzip buttons unpack an archive right where it is, never replace a file you already have, and then move the archive to <span class="f" style="display:inline">{{.RarsRoot}}</span>, in a folder named like the one it came from. For Sims2Pack files, "Install with Clean Installer" opens the pack in the Sims2Pack Clean Installer: click Install there once, then close its window. Grim Sweeper then moves the new package files next to where the pack was and puts the pack in <span class="f" style="display:inline">{{.PacksRoot}}</span>.{{end}}</p>
{{range capS .NotInstalled}}<div class="item"><div class="f" data-a="{{.}}">{{.}}</div></div>{{end}}{{if over (len .NotInstalled)}}<p class="note">And {{over (len .NotInstalled)}} more not shown.</p>{{end}}{{else}}{{template "clear"}}{{end}}</section>

<section id="mis"><h2>Switched off or misnamed <span class="n {{if .Misnamed}}blue{{else}}ok{{end}}">{{len .Misnamed}}</span></h2>
<p class="why">Files with a doubled or changed ending, such as .package.package or .package.off. Files that do not end in .package are not loaded.</p>
{{if .Misnamed}}{{template "list" .Misnamed}}{{else}}{{template "clear"}}{{end}}</section>

<section id="deep"><h2>Buried too deep or path too long <span class="n {{if or .Deep .LongPaths}}blue{{else}}ok{{end}}">{{len2 .Deep .LongPaths}}</span></h2>
<p class="why">Files five or more folders down may not be read by the game, and very long paths can fail on Windows.</p>
{{if or .Deep .LongPaths}}<p class="do"><b>What to do:</b> move them closer to the top of Downloads.</p>{{template "list" .Deep}}{{template "list" .LongPaths}}{{else}}{{template "clear"}}{{end}}</section>

<section id="tidy"><h2>Tidy up <span class="n {{if or .Junk .EmptyDirs}}grey{{else}}ok{{end}}">{{len2 .Junk .EmptyDirs}}</span></h2>
<p class="why">Harmless leftovers: system junk files and empty folders.</p>
{{if or .Junk .EmptyDirs}}{{template "list" .Junk}}{{template "list" .EmptyDirs}}{{else}}{{template "clear"}}{{end}}
{{if .OtherTotal}}<p class="note">Other files the game ignores: {{range $i, $e := .OtherExt}}{{if $i}}, {{end}}{{$e.Count}} {{$e.Ext}}{{end}}. Read me files and pictures are fine to keep.</p>{{end}}</section>

</div>
<div class="view" id="v-crumple">
<div class="grp" id="g-crumple"><b>Mrs. Crumplebottom's Disapprovals</b><span>Mods and content that cannot behave together. She has noticed.</span></div>

<section id="mods"><h2>Mod conflicts <span class="n {{if .ModConflicts}}red{{else}}ok{{end}}">{{len .ModConflicts}}</span></h2>
<p class="why">Two or more files change the same piece of game behaviour, and their versions are different. Only one can be used, so part of the other mod will silently stop working.</p>
{{if .ModConflicts}}<p class="do"><b>What to do:</b> check whether the files are two versions of the same mod (keep the newer one) or two different mods (check the creators' notes for compatibility). Some mods are designed to override another on purpose, so not every entry here is a problem.</p>{{template "groups" .ModConflicts}}{{else}}{{template "clear"}}{{end}}</section>

{{define "guidlist"}}{{range .}}<div class="item"><b>ID {{.GUID}}</b>{{range .Uses}}<div class="f" data-p="{{.File}}">{{.File}}<span class="tag">{{.Object}}</span></div>{{end}}</div>{{end}}{{end}}
<section id="guidsame"><h2>Same ID, same file name <span class="n {{if .GUIDSame}}red{{else}}ok{{end}}">{{len .GUIDSame}}</span></h2>
<p class="why">Packages with exactly the same file name, sitting in different folders, that carry the same object ID. Almost always one download installed twice, or an old and a new version of it. Only one can show up in the game.</p>
{{if .GUIDSame}}<p class="do"><b>What to do:</b> keep one copy, the newest if they differ.</p>
{{template "guidlist" .GUIDSame}}{{else}}{{template "clear"}}{{end}}
<p class="note">Looking for a file you have twice under the same name? When the two copies are exactly alike they are listed in <a class="jump" href="#dups">Identical files</a>{{if .DupFiles}} ({{len .DupFiles}} groups){{end}}. Clothes, hair, skins and make up have no object ID, so they never appear here: their same named copies are in <a class="jump" href="#dups">Identical files</a> or in <a class="jump" href="#names">Same file name, different content</a>.</p></section>

<section id="guidsim"><h2>Same ID, similar file names <span class="n {{if .GUIDSimilar}}red{{else}}ok{{end}}">{{len .GUIDSimilar}}</span></h2>
<p class="why">Packages with related names that carry the same object ID, such as a mod and its v2, a fix, a copy or an alternate version. Only one can show up in the game.</p>
{{if .GUIDSimilar}}<p class="do"><b>What to do:</b> they are probably versions of one thing. Keep the one you want.</p>
{{template "guidlist" .GUIDSimilar}}{{else}}{{template "clear"}}{{end}}</section>
{{if .GUIDOther}}
<section id="guidoth"><h2>Same ID, different file names <span class="n red">{{len .GUIDOther}}</span></h2>
<p class="why">Packages whose names have nothing in common but carry the same object ID. These are most likely different objects fighting over one ID: only one shows up in the catalogue, or objects swap places in your lots.</p>
<p class="do"><b>What to do:</b> decide which object you want and take the other out.</p>
{{template "guidlist" .GUIDOther}}</section>{{end}}

<section id="over"><h2>Content replaced by another file <span class="n {{if .Overrides}}amber{{else}}ok{{end}}">{{len .Overrides}}</span></h2>
<p class="why">Two or more files carry the same mesh, texture or other content piece with different contents. The game uses only one of them. This is normal for a fix or an edited version, and a problem when it is an accident.</p>
{{if .Overrides}}<p class="do"><b>What to do:</b> if one file is a fixed or newer version of the other, you can usually remove the older one.</p>{{template "groups" .Overrides}}{{else}}{{template "clear"}}{{end}}</section>

</div>
<div class="view" id="v-dagdag">
<div class="grp" id="g-dagdag"><b>Dag Dag Duplicates</b><span>Time to say goodbye to the extra copies.</span></div>

<section id="dups"><h2>Identical files <span class="n {{if .DupFiles}}amber{{else}}ok{{end}}">{{len .DupFiles}}</span></h2>
<p class="why">These files are exact copies of each other under different names or in different folders.{{if .DupFiles}} Removing the extras would free about {{bytes .DupWasted}}.{{end}}</p>
{{if .DupFiles}}<p class="do"><b>What to do:</b> keep one copy from each group.{{if .Live}} "Keep one of each" leaves the copy in the last folder and takes the others out for testing.{{end}}</p>
{{range .DupFiles}}<div class="item"><div class="meta">{{len .Files}} copies, {{bytes .Size}} each</div>{{range .Files}}<div class="f" data-p="{{.}}">{{.}}</div>{{end}}</div>{{end}}{{else}}{{template "clear"}}{{end}}</section>

<section id="names"><h2>Same file name, different content <span class="n {{if .SameName}}amber{{else}}ok{{end}}">{{len .SameName}}</span></h2>
<p class="why">Files with the same name in different folders that are not the same inside. Often an old and a new version of one download.</p>
{{if .SameName}}<p class="do"><b>What to do:</b> compare dates and sizes, and keep the version you want.</p>
{{range .SameName}}<div class="item"><b>{{.Name}}</b>{{range .Files}}<div class="f">{{.}}</div>{{end}}</div>{{end}}{{else}}{{template "clear"}}{{end}}</section>

<section id="red"><h2>Shared pieces that are identical <span class="n {{if .Redundant}}blue{{else}}ok{{end}}">{{len .Redundant}}</span></h2>
<p class="why">Different files that include the very same piece, for example a mesh bundled into more than one download. This is harmless. It is listed so you know the files overlap.</p>
{{if .Redundant}}{{template "groups" .Redundant}}{{else}}{{template "clear"}}{{end}}</section>

</div>
<div class="view" id="v-ask">{{template "askhtml" .}}</div>

<footer>Made with Grim Sweeper {{.Version}}. "Loads last" follows the usual rule that the game reads Downloads in alphabetical order, with loose files in a folder read after its subfolders. Treat it as a strong hint.</footer>
</div>
<script>
(function(){
// every section's text and results sit in a white box under its title
[].forEach.call(document.querySelectorAll('section'),function(sec){var h=sec.querySelector('h2');if(!h)return;
var box=document.createElement('div');box.className='secbody';
while(h.nextSibling)box.appendChild(h.nextSibling);sec.appendChild(box)});
var KEY='s2dc-reviewed',store={},canSave=true;
try{store=JSON.parse(localStorage.getItem(KEY)||'{}')}catch(e){canSave=false}
function save(){try{localStorage.setItem(KEY,JSON.stringify(store))}catch(e){canSave=false}
document.getElementById('nosave').hidden=canSave}
function hash(s){var h=5381;for(var i=0;i<s.length;i++){h=((h<<5)+h+s.charCodeAt(i))|0}return (h>>>0).toString(36)}
var items=[].slice.call(document.querySelectorAll('section .item'));
items.forEach(function(el){
var sec=el.closest('section');
var files=[].map.call(el.querySelectorAll('.f'),function(f){return f.firstChild?f.firstChild.textContent.trim():''});
var id=sec.id+':'+hash(files.join('|'));
el.dataset.k=id;
var lab=document.createElement('label');lab.className='rv';
var cb=document.createElement('input');cb.type='checkbox';cb.checked=!!store[id];
lab.appendChild(cb);lab.appendChild(document.createTextNode('Reviewed'));
lab.addEventListener('click',function(e){e.stopPropagation()});
cb.addEventListener('change',function(){if(cb.checked){store[id]=1}else{delete store[id]}
el.classList.toggle('done',cb.checked);save();count()});
var host=el.tagName==='DETAILS'?el.querySelector('summary'):el;
host.insertBefore(lab,host.firstChild);
if(cb.checked)el.classList.add('done');
});
document.querySelectorAll('section').forEach(function(sec){
if(sec.querySelector('.item')){var s=document.createElement('span');s.className='sc';sec.querySelector('h2').appendChild(s)}});
function count(){var d=0,cur=document.querySelector('.view.on'),here=items.filter(function(el){return !cur||cur.contains(el)});
here.forEach(function(el){if(el.classList.contains('done'))d++});
document.getElementById('prog').textContent=here.length?d+' of '+here.length+' reviewed':'';
document.querySelectorAll('section').forEach(function(sec){var sc=sec.querySelector('.sc');if(!sc)return;
var all=sec.querySelectorAll('.item').length,dn=sec.querySelectorAll('.item.done').length;
sc.textContent=dn===all?'all reviewed':dn+' reviewed, '+(all-dn)+' to go'})}
var hide=document.getElementById('hide');
try{hide.checked=localStorage.getItem(KEY+'-hide')==='1'}catch(e){}
function applyHide(){document.body.classList.toggle('hidedone',hide.checked);try{localStorage.setItem(KEY+'-hide',hide.checked?'1':'0')}catch(e){}}
hide.addEventListener('change',applyHide);applyHide();
document.getElementById('reset').addEventListener('click',function(){
if(!confirm('Clear every Reviewed check in this report?'))return;
store={};save();items.forEach(function(el){el.classList.remove('done');el.querySelector('.rv input').checked=false});count()});
var secs=[].slice.call(document.querySelectorAll('section')),shut={};
try{shut=JSON.parse(localStorage.getItem(KEY+'-shut')||'{}')}catch(e){}
function saveShut(){try{localStorage.setItem(KEY+'-shut',JSON.stringify(shut))}catch(e){}}
function setShut(sec,v){sec.classList.toggle('shut',v);if(v){shut[sec.id]=1}else{delete shut[sec.id]}}
secs.forEach(function(sec){if(shut[sec.id])sec.classList.add('shut');
var h=sec.querySelector('h2');h.title='Click to collapse or expand';
h.addEventListener('click',function(){setShut(sec,!sec.classList.contains('shut'));saveShut()})});
document.getElementById('shutall').addEventListener('click',function(){secs.forEach(function(s){setShut(s,true)});saveShut()});
document.getElementById('openall').addEventListener('click',function(){secs.forEach(function(s){setShut(s,false)});saveShut()});
document.querySelectorAll('nav a').forEach(function(a){a.addEventListener('click',function(){
var sec=document.getElementById(a.getAttribute('href').slice(1));if(sec){setShut(sec,false);saveShut()}})});
document.querySelectorAll('a.jump').forEach(function(a){a.addEventListener('click',function(){
var sec=document.getElementById(a.getAttribute('href').slice(1));if(sec){setShut(sec,false);saveShut()}})});
var q=document.getElementById('q');
q.addEventListener('input',function(){var v=q.value.toLowerCase();
if(v)secs.forEach(function(s){s.classList.remove('shut')});else secs.forEach(function(s){s.classList.toggle('shut',!!shut[s.id])});
items.forEach(function(el){el.style.display=!v||el.textContent.toLowerCase().indexOf(v)>=0?'':'none'})});
count();document.getElementById('nosave').hidden=canSave;
// screens: one view at a time, chosen with the buttons at the top
var VIEWS=['home','social','crumple','dagdag','repo','boo','ask'];
function showView(v,keepScroll){if(VIEWS.indexOf(v)<0)v='home';
VIEWS.forEach(function(x){var el=document.getElementById('v-'+x);if(el)el.classList.toggle('on',x===v);document.body.classList.toggle('v-'+x,x===v)});
[].forEach.call(document.querySelectorAll('#tabs button'),function(b){b.classList.toggle('on',b.dataset.v===v)});
count();if(!keepScroll)window.scrollTo(0,0)}
function viewOf(el){var w=el&&el.closest('.view');return w?w.id.slice(2):null}
function go(){var h=decodeURIComponent(location.hash.slice(1));
if(!h){showView('home');return}
if(h.indexOf('v-')===0){showView(h.slice(2));return}
var el=document.getElementById(h),v=viewOf(el);
if(v){showView(v,true);if(el.tagName==='SECTION'){el.classList.remove('shut')}
var top=el.getBoundingClientRect().top+window.scrollY-document.getElementById('tabs').offsetHeight-8;window.scrollTo(0,Math.max(0,top))}else showView('home')}
window.addEventListener('hashchange',go);
[].forEach.call(document.querySelectorAll('[data-v]'),function(b){b.addEventListener('click',function(){
var t='#v-'+b.dataset.v;if(location.hash===t){showView(b.dataset.v)}else{location.hash=t}})});
window.gsShow=function(id){if(location.hash==='#'+id){go()}else{location.hash=id}};
go();
})();
</script>{{template "askjs" .}}{{template "confjs" .}}{{template "livejs" .}}{{template "i18njs" .}}</body></html>`
~~~~

## ask.go

SHA-256: `2c63b7f15db0febedb3ae66d32f3b8d6ad1eb51ec68207c828b1dacffcb4da0f`

~~~~go
package main

// The "What caused this?" helper. It runs inside the report with no internet:
// it matches the words of a described problem against file names, object names
// and the scan findings, then ranks the likely causes.
const askTmpl = `{{define "askcss"}}
.ask{background:var(--card);border:1px solid var(--line);border-left:4px solid var(--red);border-radius:12px;padding:16px 18px;margin:0 0 22px}
.ask h2{cursor:default;margin-bottom:2px}
.ask textarea{width:100%;min-height:64px;padding:10px 12px;border-radius:10px;border:1px solid var(--line);background:var(--bg);color:var(--ink);font:inherit;resize:vertical;margin:8px 0}
.ask .row{display:flex;gap:10px;flex-wrap:wrap;align-items:center}
.ask button{border:1px solid var(--line);background:var(--card);color:var(--ink);border-radius:8px;padding:7px 15px;font-size:15px;cursor:pointer}
.ask button.go{background:var(--red);border-color:var(--red);color:var(--ink);font-weight:600}
.ask button:hover{border-color:var(--pink)}
.ask button.go:hover{background:#c40000;border-color:#c40000}
#ans{margin-top:14px}
#ans[hidden]{display:none}
.ask .tip{margin:14px 0 0;padding:10px 12px;border:1px solid var(--line);border-left:4px solid var(--pink);border-radius:8px;font-size:14px}
#promptbox{margin-top:14px}
#promptbox h3{font:400 22px var(--title);margin:0 0 4px}
.ask #promptout{min-height:220px;font-family:var(--mono);font-size:14px}
.ask .one{margin:0;color:var(--ink)}
.how{margin-top:16px;padding-top:12px;border-top:1px solid var(--line);font-size:14px;color:var(--muted)}
.how b{color:var(--pink);font-size:15px;letter-spacing:.06em;text-transform:uppercase}
.how p{margin:6px 0 0}
#ans h3{font:400 22px var(--title);margin:16px 0 6px}
.cause{border:1px solid var(--line);border-left:4px solid var(--grey);border-radius:8px;padding:9px 12px;margin:0 0 8px}
.cause.hi{border-left-color:var(--red)}.cause.mid{border-left-color:var(--pink)}.cause.lo{border-left-color:var(--grey)}
.cause b{display:block}
.cause a{color:var(--pink);font-size:14px}
#ans ul{margin:4px 0 0 18px;padding:0}
#ans li{margin:3px 0}
{{end}}

{{define "askhtml"}}
<div class="grp" id="g-ask"><b>Wabadebadoo?</b><span>Something is on fire in your game? Describe it and take the problem to an AI chat.</span></div>
<div class="ask" id="ask">
<p class="one">Describe the problem and I will write a ready message for an AI chat, with what this scan found about it.</p>
<textarea id="askq" placeholder="Example: I installed a replacement for the police car but it does not change"></textarea>
<div class="row"><button class="go" id="askprompt" type="button">Make a prompt for an AI chat</button><span class="note" id="askmsg"></span></div>
<div id="ans" hidden></div>
<div id="promptbox" hidden><h3>Your prompt is ready</h3>
<p class="note" style="margin:0 0 6px">Fill in the blanks under "Details only I know" (you can type right in the box), then copy it and paste it into an AI chat. A screenshot of the problem helps a lot too. It shows file and folder names from inside Downloads only, never your user name or full paths.</p>
<textarea id="promptout"></textarea>
<div class="row"><button class="go" id="promptcopy" type="button">Copy prompt</button><span class="note" id="promptmsg"></span></div></div>
<p class="tip"><b>Our suggestion:</b> paste the prompt into Claude and pick the Fable model. Any AI chat can work, and none of them is always right, so treat the answer as advice: test a change by moving a file out of Downloads, never by deleting it.</p>
<div class="how"><b>How it works</b>
<p>Write what is going wrong in your own words and mention the item or the creator. I pick out the important words and look for files, folders and objects in your Downloads with those names.</p>
<p>Then I write a message you can paste into an AI chat. It holds your problem, what this scan found for the matching files, and the facts about each one: size, which game it is for, the objects inside with their IDs, and the model they use. It also has a few blanks for things only you know, like when the problem happens and what you installed.</p>
<p>I work offline by matching words, so if the prompt lists no matching files, try the creator's name or part of the real file name and press the button again.</p></div>
</div>
{{end}}

{{define "askjs"}}
<script>
var DATA={{.Index}};
(function(){
var STOP={};
('a an the i my me it its is are am to of for and or but in on at with was were be been this that these those have has had do does did not no dont doesnt didnt cant wont isnt when after before then they them there so as by from just very still really also any some all one new old game sims sim installed install installing downloaded download downloads put added add file files package packages mod mods cc custom content '+
'el la los las un una unos unas de del al y o pero en con por para que se mi mis me lo le les es son esta este esto estos estas ya si cuando como muy mas ahora todavia sigue siguen juego instale instalado instalada descargue descargado descargada archivo archivos contenido personalizado reemplazo reemplazos remplazo reemplaza cambia cambio cambian funciona funcionan aparece aparecen sale salen nada problema hay tengo tiene pasa veo ver quiero cosa cosas objeto objetos nuevo nueva puse agregue ni nunca otro otra pero tambien solo hace hizo porque cuando donde '+
'replacer replacers replacement replacements replace replaces replaced default defaults override overrides working work works worked show shows showing showed shown change changes changed changing appear appears appeared missing gone crash crashes crashed crashing freeze freezes wrong problem issue broken thing things item items object objects anymore instead nothing happens happen get gets got see seen look looks like want use using used make makes made think thought seems seem tried try keeps keep now today ingame flash flashing flashes blue invisible pie menu option options interaction slow lag laggy loading stuck reset resets jump jumps bug bugs glitch error errors vanish disappear disappears disappeared').split(' ').forEach(function(w){STOP[w]=1});
var SYN={cop:['police','patrol'],police:['cop'],car:['vehicle','carpool','cars'],vehicle:['car'],taxi:['cab'],hair:['hairs','hairstyle'],skin:['skintone','skins'],eye:['eyes'],eyes:['eye'],brow:['eyebrow','eyebrows'],bed:['beds','bedding'],kid:['child','children'],kids:['child','children'],child:['children','kid'],baby:['babies','infant'],toddler:['toddlers'],clothes:['clothing','outfit','clth'],clothing:['clothes','clth'],dress:['gown'],makeup:['mkup'],jewelry:['jwl','jewellery'],accessory:['accs','accessories'],food:['foods'],phone:['cellphone','cllphone'],wall:['walls','wallpaper'],floor:['floors'],door:['doors'],window:['windows'],sky:['skybox','horizon'],lighting:['light','lights','radiance'],light:['lights','lamp','lamps'],lamp:['lamps'],ui:['interface'],pet:['pets'],dog:['dogs'],cat:['cats'],horse:['horses'],plant:['plants'],mailbox:['mail'],career:['careers'],witch:['witches'],vampire:['vampires'],alien:['aliens'],beard:['beards'],tattoo:['tattoos'],terrain:['terrainpaint','terrainpaints'],road:['roads'],
policia:['police','cop'],patrulla:['police','patrol'],coche:['car','vehicle'],carro:['car','vehicle'],auto:['car','vehicle'],vehiculo:['vehicle','car'],camion:['truck'],pelo:['hair'],cabello:['hair'],peinado:['hair','hairstyle'],piel:['skin','skintone'],ojos:['eye','eyes'],ojo:['eye'],cejas:['brow','eyebrow'],cama:['bed'],nino:['child','kid'],nina:['child','kid'],ninos:['child','children'],bebe:['baby'],ropa:['clothes','clothing','clth'],vestido:['dress'],maquillaje:['makeup','mkup'],joyeria:['jewelry','jwl'],accesorio:['accessory','accs'],comida:['food'],telefono:['phone'],celular:['cellphone','phone'],pared:['wall'],piso:['floor'],suelo:['floor'],puerta:['door'],ventana:['window'],cielo:['sky','skybox'],luz:['light','lighting'],luces:['lights','lighting'],lampara:['lamp','light'],mascota:['pet'],mascotas:['pets'],perro:['dog'],gato:['cat'],caballo:['horse'],planta:['plant'],plantas:['plants'],buzon:['mailbox'],carrera:['career'],bruja:['witch'],vampiro:['vampire'],extraterrestre:['alien'],barba:['beard'],tatuaje:['tattoo'],terreno:['terrain'],calle:['road'],carretera:['road'],exterminador:['exterminator'],carruaje:['carriage'],sofa:['sofa','couch'],silla:['chair'],mesa:['table'],refrigerador:['fridge'],nevera:['fridge'],estufa:['stove'],cocina:['kitchen'],bano:['bath','bathroom'],ducha:['shower'],regadera:['shower'],inodoro:['toilet'],espejo:['mirror'],taxi:['taxi','cab'],musica:['music'],radio:['radio'],tele:['tv','television'],television:['tv','television'],computadora:['computer'],cuadro:['painting','picture'],alfombra:['rug'],cortinas:['curtains'],escalera:['stairs'],techo:['roof'],jardin:['garden'],arbol:['tree'],flores:['flowers'],zapatos:['shoes'],sombrero:['hat'],lentes:['glasses'],gafas:['glasses']};
var SYM=[
['nochange',/no (cambia|funciona|aparece|sale|se ve|reemplaza|carga|hace nada)|sigue (igual|siendo|apareciendo)|sin efecto|no pasa nada|reemplaz|remplaz|(doesn.?t|does not|didn.?t|won.?t|isn.?t|not|never|no) (chang|work|show|appear|replac|load|do anything)|no effect|nothing (happen|chang)|still (the |looks? )?(same|old|default|original|maxis)|replac|default|overrid/],
['flashing',/parpade|azul|sin textura|textura|cabeza flotante|cuadro negro|flash|blue|missing (texture|mesh)|invisible|no texture|floating head|black (box|square)/],
['crash',/se (cierra|traba|congela)|crashea|no (abre|inicia|arranca)|congel|crash|freez|stuck|won.?t (start|load|open)|closes|error|quits/],
['swapped',/objeto (equivocado|diferente|distinto)|se (cambia|convierte) en|desaparec|no (lo |la )?encuentro|no aparece en (el )?(catalogo|modo)|wrong (object|item|thing)|swap|turned into|different (object|item)|disappear|vanish|gone from|can.?t find|not in (the )?(catalog|catalogue|buy|build)|missing from/],
['behave',/se reinicia|menu|opcion|interaccion|deja de|reset|jump|bug|glitch|pie menu|option|interaction|autonom|stop(s|ped)? (doing|working)|keeps? /],
['slow',/lento|tarda|carga(ndo)? mucho|slow|lag|long(er)? load|takes forever|loading/]];
var SECNAME={broken:'Broken or unreadable files',damaged:'Files cut short',empty:'Empty packages',wrong:'Files made for another game',mods:'Mod conflicts',guidsame:'Same ID, same file name',guidsim:'Same ID, similar file names',guidoth:'Same ID, different file names',over:'Content replaced by another file',dups:'Identical files',names:'Same file name, different content',red:'Shared pieces that are identical',notinst:'Not installed yet',mis:'Switched off or misnamed',deep:'Buried too deep or path too long'};
var BASE={broken:100,empty:100,damaged:95,wrong:95,notinst:90,mis:90,guids:80,deep:60,names:45,dups:30,red:10};
var TIPS={
nochange:['A replacement only works when nothing else replaces the same thing. Look for a second replacement under a different name or from another creator.','Delete the game cache files (Groups.cache and Accessory.cache in your Sims 2 documents folder), then restart the game.','Check the download page: it may need an expansion pack, or it may replace only one version of the item.','Make sure custom content is turned on in the game options.'],
flashing:['Blue flashing or invisible items usually mean a missing mesh or texture. Download the mesh again from the creator\'s page. A missing piece check is planned for a later version of Grim Sweeper.'],
crash:['Take out your newest downloads first. If the crash stops, add them back half at a time until it returns.','Delete the game cache files (Groups.cache and Accessory.cache), then restart.'],
swapped:['Items that vanish or swap places usually share an object ID with another download. See the "Same ID" sections.','A recolour only shows up when its mesh is also installed.'],
behave:['Two mods that change the same behaviour cannot both work. See the section "Mod conflicts".','Check that the mod matches your game version and expansion packs.'],
slow:['Broken files and exact copies make loading slower. Clear the red and amber sections first.'],
any:['Delete the game cache files (Groups.cache and Accessory.cache in your Sims 2 documents folder), then restart the game.','Take out half of your downloads and test. Repeat with the half that still has the problem until you find the file.']};
var prepared=false,last=null;
function fold(s){return String(s).normalize('NFD').replace(/[\u0300-\u036f]/g,'')}
function words(s){return fold(s).replace(/([a-z])([A-Z])/g,'$1 $2').toLowerCase().split(/[^a-z0-9]+/).filter(Boolean)}
function prep(){if(prepared)return;DATA.forEach(function(d){var i=d.p.lastIndexOf('/');
d._n=words(d.p.slice(i+1).replace(/\.[a-z0-9]+$/i,''));d._d=i>0?words(d.p.slice(0,i)):[];d._o=words((d.o||[]).join(' '))});prepared=true}
function hit(ws,t){for(var i=0;i<ws.length;i++){var w=ws[i];if(t.length<=3){if(w===t||w===t+'s')return true}else if(w.indexOf(t)>=0)return true}return false}
function esc(s){return String(s).replace(/[&<>"]/g,function(c){return{'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]})}
function list(a){return a.map(function(x){return '<div class="f">'+esc(x)+'</div>'}).join('')}
function describe(f,sym){var s=f.s.indexOf('guid')===0?'guids':f.s,w=BASE[s]||0,t='',lvl='lo';
if(s==='broken'){t='The game cannot read this file ('+f.t+').'}
else if(s==='damaged'){t='This file is cut short, so the game may load only part of it.'}
else if(s==='empty'){t='This file is empty inside, so the game loads nothing from it. Download it again.'}
else if(s==='wrong'){t='This file was made for another Sims game. The Sims 2 ignores it.'}
else if(s==='notinst'){t='This is still an archive. The game never loaded what is inside it.'}
else if(s==='mis'){t='The name does not end in .package, so the game skips this file.'}
else if(s==='deep'){t=f.t==='long'?'The path to this file is very long and may fail to load.':'This file sits five or more folders deep and may not be read.'}
else if(s==='guids'){t='It shares an object ID with another file. Only one of them can show up in the game.'}
else if(s==='names'){t='Another file has the same name with different content. You may be running an old version.'}
else if(s==='dups'){t='There is an exact copy of this file. Harmless, but one can go.'}
else if(s==='red'){t='It shares identical pieces with another file. Harmless.'}
else if(s==='mods'||s==='over'){var what=s==='mods'?'changes the same game behaviour':'carries the same mesh or texture';
if(f.w==='lose'){w=85;t='Another file '+what+' and loads later, so it probably wins. This file may be doing nothing.'}
else{w=50;t='This file loads last and overrides part of another file. If what you expected comes from the other file, this one is blocking it.'}}
if(sym.nochange&&(f.w==='lose'||s==='notinst'||s==='mis'||s==='empty'))w+=10;
if(sym.swapped&&s==='guids')w+=15;
if(sym.flashing&&(s==='over'||s==='broken'||s==='damaged'))w+=10;
if(sym.crash&&(s==='broken'||s==='damaged'||s==='wrong'))w+=10;
if(sym.behave&&s==='mods')w+=15;
lvl=w>=80?'hi':w>=45?'mid':'lo';
return{w:w,t:t,lvl:lvl}}
function run(){prep();
var raw=document.getElementById('askq').value.trim(),ans=document.getElementById('ans'),msg=document.getElementById('askmsg');
msg.textContent='';document.getElementById('promptbox').hidden=true;last=null;
if(!raw){ans.innerHTML='';msg.textContent='Describe the problem first.';return}
var low=fold(raw.toLowerCase()).replace(/[‘’]/g,"'"),sym={},any=false;
SYM.forEach(function(p){if(p[1].test(low)){sym[p[0]]=true;any=true}});
var toks=[];words(low.replace(/'/g,'')).forEach(function(w){if(w.length<2||STOP[w]||/^\d+$/.test(w))return;if(toks.indexOf(w)<0)toks.push(w)});
var groups=toks.map(function(t){var g=[t];if(t.length>3&&/s$/.test(t))g.push(t.slice(0,-1));(SYN[t]||[]).forEach(function(x){g.push(x)});return g});
var matches=[];
if(groups.length){DATA.forEach(function(d){var c=0,sc=0;groups.forEach(function(g){var inN=false,inD=false,inO=false;
g.forEach(function(t){inN=inN||hit(d._n,t);inD=inD||hit(d._d,t);inO=inO||hit(d._o,t)});
if(inN||inD||inO){c++;sc+=(inN?3:0)+(inO?3:0)+(inD?1:0)}});
if(c)matches.push({d:d,c:c,sc:sc+(d.f?2:0)})})}
matches.sort(function(a,b){return b.c-a.c||b.sc-a.sc||(a.d.p<b.d.p?-1:1)});
var best=matches.length?matches[0].c:0;
var strong=matches.filter(function(m){return m.c===best});
var html='',text='';
if(!toks.length){html+='<p>I could not pick out the name of an item or creator. Add a word or two that would be in the file name.</p>'}
else if(!matches.length){html+='<h3>No matching file found</h3><p>Nothing in your Downloads folder has these words in a file, folder or object name: <b>'+esc(toks.join(', '))+'</b>.</p><ul><li>The download may not be in this Downloads folder at all, or may be named very differently. Try the creator\'s name or part of the real file name.</li><li>If you installed it as a zip or Sims2Pack, check the section "Not installed yet".</li></ul>';text+='No file matched the words: '+toks.join(', ')+'\n'}
else{
var causes=[];strong.forEach(function(m){(m.d.f||[]).forEach(function(f){var c=describe(f,sym);c.p=m.d.p;c.f=f;causes.push(c)})});
causes.sort(function(a,b){return b.w-a.w});
var seenC={};causes=causes.filter(function(c){var k=c.p+'|'+c.f.s+'|'+(c.f.w||'')+'|'+(c.f.o||[]).join(',');if(seenC[k])return false;seenC[k]=1;return true});
var shown=causes.slice(0,12);
html+='<h3>Probable causes</h3>';
if(!shown.length){html+='<p>The scan found <b>nothing wrong</b> with the '+strong.length+' matching file'+(strong.length===1?'':'s')+'. The cause is probably something the scan cannot see. Check the list further down.</p>';text+='Scan found no problems with the matching files.\n'}
shown.forEach(function(c,i){var o=(c.f.o||[]).slice(0,4);
html+='<div class="cause '+c.lvl+'"><b>'+(i+1)+'. '+esc(c.t)+'</b><div class="f">'+esc(c.p)+'</div>'+(o.length?'<div class="meta">'+(c.f.w==='lose'?'Loads over it:':'Other file'+(o.length>1?'s':'')+':')+'</div>'+list(c.f.w==='lose'&&c.f.t?[c.f.t]:o):'')+'<a href="#'+c.f.s+'" data-sec="'+c.f.s+'" data-find="'+esc(c.p)+'">Show in "'+SECNAME[c.f.s]+'"</a></div>';
text+=(i+1)+'. '+c.t+'\n   File: '+c.p+'\n'+(o.length?'   Other: '+o.join('; ')+'\n':'')});
if(causes.length>shown.length)html+='<p class="note">And '+(causes.length-shown.length)+' more findings on matching files.</p>';
html+='<h3>Files that match your description ('+strong.length+')</h3>';
strong.slice(0,15).forEach(function(m){html+='<div class="f">'+esc(m.d.p)+(m.d.f?' <span class="tag diff">'+m.d.f.length+' finding'+(m.d.f.length===1?'':'s')+'</span>':' <span class="tag">no findings</span>')+(m.d.o?' <span class="tag">'+esc(m.d.o.slice(0,2).join(', '))+'</span>':'')+'</div>'});
if(strong.length>15)html+='<p class="note">And '+(strong.length-15)+' more. Add another word to narrow it down.</p>';

if(best<groups.length)html+='<p class="note">No file matched all of your words, so these match '+best+' of '+groups.length+'.</p>'}
var tips=[];Object.keys(sym).forEach(function(k){(TIPS[k]||[]).forEach(function(t){if(tips.indexOf(t)<0)tips.push(t)})});
if(!any)tips=TIPS.any.slice();
html+='<h3>Also worth checking</h3><ul>'+tips.map(function(t){return '<li>'+esc(t)+'</li>'}).join('')+'</ul>';
ans.innerHTML=html;last={raw:raw,found:text,files:(toks.length?strong.slice(0,15):[]).map(function(m){return m.d}),more:Math.max(0,strong.length-15)};
ans.querySelectorAll('a[data-sec]').forEach(function(a){a.addEventListener('click',function(){
var sec=document.getElementById(a.dataset.sec);if(sec)sec.classList.remove('shut');
var q=document.getElementById('q');q.value=a.dataset.find.split('/').pop();q.dispatchEvent(new Event('input'))})})}
document.getElementById('askq').addEventListener('keydown',function(e){if(e.key==='Enter'&&!e.shiftKey){e.preventDefault();document.getElementById('askprompt').click()}});
function sz(n){if(n==null)return '';if(n<1024)return n+' bytes';if(n<1048576)return Math.round(n/1024)+' KB';return (n/1048576).toFixed(1)+' MB'}
function gameOf(d){var f=d.f||[];
for(var i=0;i<f.length;i++){if(f[i].s==='wrong')return 'made for another game, not The Sims 2';if(f[i].s==='broken')return 'not a readable package file'}
if(!/\.package$/i.test(d.p))return 'not a .package file, the game skips it';
return d.r===0?'Sims 2 package, but empty':'Sims 2 package'}
function buildPrompt(){var L=[];
L.push('I play The Sims 2 on PC with custom content and mods. I scanned my Downloads folder with a tool called Grim Sweeper, and I need help finding the cause of a problem.','');
L.push('MY PROBLEM',last.raw,'');
L.push('DETAILS ONLY I KNOW (I filled these in before sending)',
'- Game edition (Ultimate Collection, Legacy Collection, discs, or Mac Super Collection): ',
'- When it happens (what my Sim is doing, which NPC, vehicle or event shows up): ',
'- What I installed for this (file name, creator, and download link if I have it): ',
'- What I already tried: ',
'- Did I fully close and restart the game after installing (yes / no): ',
'- Was the problem already happening when I last saved (for example a car or NPC already on its way or parked): ',
'- I can send a screenshot of the problem: yes / no','');
L.push('WHAT THE SCAN FOUND FOR THE FILES THAT MATCH MY DESCRIPTION');
L.push(last.found?last.found.replace(/\n+$/,''):'The tool could not pick out an item or creator name from my description, so it matched no files.','');
if(last.files.length){L.push('FILES THAT MATCH MY DESCRIPTION (paths are inside my Downloads folder, with file size, number of items inside, which game the file is for, the objects inside with their IDs, and the model each object uses)');
last.files.forEach(function(d){var info=[];if(d.s!=null)info.push(sz(d.s));if(d.r>=0)info.push(d.r+(d.r===1?' item':' items')+' inside');info.push(gameOf(d));
L.push('- '+d.p+'  ('+info.join(', ')+')');
var objs=(d.i&&d.i.length)?d.i:(d.o||[]);if(objs.length)L.push('    objects inside (with their IDs): '+objs.slice(0,4).join('; '));
if(d.m&&d.m.length)L.push('    model it uses: '+d.m.join(', '))});
if(last.more)L.push('- and '+last.more+' more');L.push('')}
L.push('MY DOWNLOADS FOLDER AT A GLANCE');
var t=document.querySelector('.tile b');if(t)L.push('- Package files: '+t.textContent);
[].forEach.call(document.querySelectorAll('nav a'),function(a){var sp=a.querySelectorAll('span');if(sp.length>1)L.push('- '+sp[0].textContent+': '+sp[1].textContent)});
L.push('','WHAT THE SCAN CANNOT SEE','Missing meshes or textures, which expansion packs I have, my game version, the game\'s own files, and anything outside the Downloads folder. It also cannot tell which object in the game I am looking at. "Loads last" in the findings is the tool\'s best guess from alphabetical order.','');
L.push('COMMON CAUSES WORTH CHECKING',
'- A download made for another game. The Sims 3 and The Sims 4 also use .package files, and some creators make the same item for several games.',
'- A file far too small for what it should hold. Objects and replacements are usually tens of KB or more, so a file of a few hundred bytes is probably empty or a failed download.',
'- A replacement made for a different object than the one I see. The game often has several objects that share one look. For example, the Law Enforcement carpool, the police who answer calls, and the Pets animal control officer all drive the same police car, and a default replacement only changes the one it was made for.',
'- Another file that replaces the same thing and loads later. Files that share an object ID replace each other.','- A change made while the game was running, or an NPC or car that was already on its way when the game was saved. The game needs a full restart to pick up new downloads.','');
L.push('HOW I WOULD LIKE YOU TO HELP','1. List the most probable causes, most likely first, and say why.','2. Give me step by step checks I can do, in plain language.','3. If any details above are missing or you need more information, ask me up to three short questions first.','4. If a screenshot would help, ask me for one.','5. Do not tell me to delete files. Suggest moving a file out of Downloads to test, so I can put it back.');
return L.join('\n')}
document.getElementById('askprompt').addEventListener('click',function(){
var raw=document.getElementById('askq').value.trim();
if(!raw){document.getElementById('askmsg').textContent='Describe the problem first.';return}
if(!last||last.raw!==raw)run();
if(!last)return;
var box=document.getElementById('promptbox'),out=document.getElementById('promptout');
out.value=window.GS_TR?GS_TR.lines(buildPrompt()):buildPrompt();box.hidden=false;document.getElementById('promptmsg').textContent='';out.scrollTop=0;
box.scrollIntoView({block:'nearest'})});
document.getElementById('promptcopy').addEventListener('click',function(){var m=document.getElementById('promptmsg'),out=document.getElementById('promptout');
function ok(){m.textContent='Copied. Paste it into your AI chat. We suggest Claude with the Fable model.'}
function manual(){out.focus();out.select();var done=false;try{done=document.execCommand('copy')}catch(e){}
m.textContent=done?'Copied. Paste it into your AI chat.':'Press Ctrl+C to copy the selected text.'}
if(navigator.clipboard&&navigator.clipboard.writeText){navigator.clipboard.writeText(out.value).then(ok,manual)}else{manual()}});
})();
</script>
{{end}}`
~~~~

## conflict.go

SHA-256: `cfa4cee55c51799835c458949ce84c288e9694167439240b6877fbc75837e9af`

~~~~go
package main

// "Boobasnot?": paste the name of a mod and see every other file in Downloads
// that edits the same thing. Works from the scan data already in the report.
const confTmpl = `{{define "confcss"}}
.ask input[type=text]{width:100%;padding:10px 12px;border-radius:10px;border:1px solid var(--line);background:var(--bg);color:var(--ink);font:inherit;margin:8px 0}
#bsug{margin:0 0 8px}
#bsug button{display:block;width:100%;text-align:left;border:0;border-bottom:1px solid var(--line);border-radius:0;background:none;padding:5px 4px;font-family:var(--mono);font-size:15px;color:var(--ink);word-break:break-all}
#bsug button:hover{background:var(--chip)}
.cause.ok{border-left-color:var(--pink)}
.pieces{font-size:14px;color:var(--muted);margin:4px 0}
{{end}}

{{define "confhtml"}}
<div class="ask" id="boo">
<h2>Boobasnot?</h2>
<p class="one">Does this conflict with... Paste the name of a mod to see if another file edits the same thing.</p>
<input type="text" id="booq" placeholder="Paste a file name, for example: Sim Blender.package" autocomplete="off" spellcheck="false">
<div id="bsug"></div>
<div class="row"><button class="go" id="boogo" type="button">Check for conflicts</button><span class="note" id="boomsg"></span></div>
<div id="booans"></div>
<div class="how"><b>How it works</b>
<p>Paste or type the name of a file from your Downloads. The whole name or just a part of it works, with or without ".package" at the end. If several files match, pick the one you mean from the list.</p>
<p>I then show every other file in your Downloads that carries the same piece of the game: the same behaviour, object ID, mesh or texture. For each one you see whether the two versions are different (a real conflict) or identical (harmless), which file loads last and probably wins, and the names of the shared pieces when they have one.</p>
<p>I only compare files that were inside Downloads during this scan. Mods you took out for testing and the game's own files are not included, so use "Scan again" after moving things.</p></div>
</div>
{{end}}

{{define "confjs"}}
<script>
(function(){
var SEC={mods:['Mod conflict','hi','Another file changes the same game behaviour and the versions are different. Only one can work.'],
guids:['Same object ID','hi','These files use the same object ID. Only one of them can show up in the game.'],
over:['Content replaced','mid','Another file carries the same mesh or texture with different contents. Only one is used.'],
names:['Same name, different content','mid','Another file has this name with different content. One may be an old version.'],
dups:['Exact copy','lo','An exact copy of this file. Harmless, but one can go.'],
red:['Identical shared pieces','lo','These files include the very same pieces. Harmless.']};
var ORDER=['mods','guids','over','names','dups','red'];
function K(s){return s.indexOf('guid')===0?'guids':s}
var GNOTE={guidsame:'The files have exactly the same name.',guidsim:'The files have similar names, so they are probably versions of one download.',guidoth:'The files have different names, so they are probably different objects.'};
var q=document.getElementById('booq'),sug=document.getElementById('bsug'),ans=document.getElementById('booans'),msg=document.getElementById('boomsg');
function esc(s){return String(s).replace(/[&<>"]/g,function(c){return{'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]})}
function norm(s){return s.toLowerCase().replace(/\\/g,'/').replace(/^["'\s]+|["'\s]+$/g,'').replace(/\.package$/,'')}
function base(p){return p.slice(p.lastIndexOf('/')+1)}
function find(v){var n=norm(v);if(n.length<2)return[];
var exact=[],part=[];DATA.forEach(function(d){if(!/\.package$/i.test(d.p))return;var lp=norm(d.p),lb=norm(base(d.p));
if(lb===n||lp===n){exact.push(d)}else if(lp.indexOf(n)>=0){part.push(d)}});
return exact.length?exact:part}
function show(d){var f=(d.f||[]).filter(function(x){return SEC[K(x.s)]});
var h='<h3>'+esc(d.p)+'</h3>';
if(!f.length){h+='<div class="cause ok"><b>No conflict found.</b>No other file in your Downloads edits the same thing as this one.</div>';return h}
f.sort(function(a,b){return ORDER.indexOf(K(a.s))-ORDER.indexOf(K(b.s))});
var real=f.filter(function(x){return x.s==='mods'||K(x.s)==='guids'||x.s==='over'}).length;
h+='<p>'+(real?'<b>Yes.</b> '+real+' conflict'+(real===1?'':'s')+' with other files':'<b>No real conflict.</b> Only harmless overlaps')+' found.</p>';
f.forEach(function(x){var s=SEC[K(x.s)],o=x.o||[];
h+='<div class="cause '+s[1]+'"><b>'+s[0]+'</b>'+esc(s[2])+(GNOTE[x.s]?' '+esc(GNOTE[x.s]):'');
if(x.n){h+='<div class="pieces">'+x.n+' shared piece'+(x.n===1?'':'s')+' ('+esc(x.c||'')+')'+(x.d?', '+x.d+' different':', all identical')+(x.i&&x.i.length?'<br>Such as: '+esc(x.i.join(', ')):'')+'</div>'}
h+='<div class="meta">Shared with:</div>'+o.map(function(p){return '<div class="f">'+esc(p)+'</div>'}).join('');
if(x.w==='lose')h+='<div class="meta">Loads last and probably wins: <span class="f">'+esc(x.t)+'</span></div>';
if(x.w==='win')h+='<div class="meta">This file loads last, so it probably wins.</div>';
h+='<a href="#'+x.s+'" data-sec="'+x.s+'" data-find="'+esc(base(d.p))+'">Show in the report</a></div>'});
return h}
function run(pick){msg.textContent='';sug.innerHTML='';
var v=q.value.trim();if(!v){ans.innerHTML='';msg.textContent='Paste or type a file name first.';return}
var m=pick?[pick]:find(v);
if(!m.length){ans.innerHTML='<p>No package file in your Downloads has <b>'+esc(v)+'</b> in its name. Try a shorter part of the name.</p>';return}
if(m.length>6){ans.innerHTML='<p>'+m.length+' files match. Pick one, or type more of the name:</p>';suggest(m,25);return}
ans.innerHTML=m.map(show).join('');
ans.querySelectorAll('a[data-sec]').forEach(function(a){a.addEventListener('click',function(){
var sec=document.getElementById(a.dataset.sec);if(sec)sec.classList.remove('shut');
var fq=document.getElementById('q');fq.value=a.dataset.find;fq.dispatchEvent(new Event('input'))})})}
function suggest(m,max){sug.innerHTML='';m.slice(0,max).forEach(function(d){var b=document.createElement('button');b.type='button';b.textContent=d.p;
b.addEventListener('click',function(){q.value=base(d.p);run(d)});sug.appendChild(b)});
if(m.length>max){var n=document.createElement('p');n.className='note';n.textContent='And '+(m.length-max)+' more.';sug.appendChild(n)}}
var timer;
q.addEventListener('input',function(){clearTimeout(timer);timer=setTimeout(function(){var v=q.value.trim();
if(norm(v).length<3){sug.innerHTML='';return}var m=find(v);if(m.length>1){suggest(m,8)}else{sug.innerHTML=''}},150)});
q.addEventListener('keydown',function(e){if(e.key==='Enter'){e.preventDefault();run()}});
document.getElementById('boogo').addEventListener('click',function(){run()});
})();
</script>
{{end}}`
~~~~

## live.go

SHA-256: `38f8667f40578d4c9656b0b5156baf0028f08ed63a5dd55c45043b47f3fcb6fe`

~~~~go
package main

// The Repo Man: buttons that take a flagged mod out of Downloads into the test
// folder and bring it back. They only work while Grim Sweeper is running.
const liveTmpl = `{{define "livecss"}}
.live{display:flex;flex-wrap:wrap;gap:10px 14px;align-items:center;margin:0 0 10px;font-size:14px;color:var(--muted)}
#livewrap{margin:0 0 16px}
.live button,.mv{border:1px solid var(--line);background:var(--card);color:var(--ink);border-radius:8px;padding:4px 10px;font-size:14px;cursor:pointer;font-family:var(--body);font-weight:500}
.live button{font-size:14px;padding:6px 13px}
.live button:hover,.mv:hover{border-color:var(--pink)}
.live button:disabled{opacity:.5;cursor:default}
.mv{margin-left:8px}
.mv:disabled{opacity:.5;cursor:default}
.f.moved{color:var(--muted)!important;font-weight:400!important}
.f.moved .mv{border-color:var(--pink);color:var(--pink)}
.mvtag{display:inline-block;background:var(--red);color:var(--ink);border-radius:6px;padding:0 7px;font-size:12px;margin-left:8px;font-family:var(--body)}
.mverr{display:block;color:#c40000;font-size:14px;font-weight:600;font-family:var(--body)}
.folder{background:var(--card);border:1px solid var(--line);border-left:4px solid var(--pink);border-radius:10px;padding:10px 14px;margin:0 0 10px;font-size:14px}
.folder .lab{color:var(--muted)}
#troot{display:block;font-family:var(--mono);word-break:break-all;margin:2px 0 8px;font-weight:600;color:var(--pink)}
#tmanual{display:flex;gap:8px;flex-wrap:wrap;margin-top:8px}
#tmanual[hidden]{display:none}
#tpath{flex:1;min-width:220px;padding:6px 10px;border-radius:8px;border:1px solid var(--line);background:var(--bg);color:var(--ink);font-size:13px}
#tmsg{display:block;margin-top:6px}
#tmsg.bad{color:#c40000}
.bulk{display:flex;gap:8px;flex-wrap:wrap;align-items:center;margin:8px 0 2px}
.bulk .mv{margin:0}
.bulk.top{margin:0 0 12px}
.bulk.top .mv{font-size:15px;padding:6px 13px}
.bulk .note.bad{color:#c40000}
.bulk .mv.keep{background:var(--red);border-color:var(--red);color:var(--ink);font-weight:600}
.bulk .mv.keep:hover{background:#c40000}
.mvtag.good{background:var(--pink);color:var(--dark)}
.staytag{display:inline-block;border:1px solid var(--pink);color:var(--pink);border-radius:6px;padding:0 7px;font-size:12px;margin-left:8px;font-family:var(--body)}
{{end}}

{{define "livehtml"}}
<div id="livewrap"><div class="grp" id="g-repo"><b>The Repo Man</b><span>He takes a mod away for testing. Unlike the real one, he brings it back.</span></div>
{{if .Live}}<div class="folder"><span class="lab">Mods you take out for testing go to:</span><span id="troot">{{.TestRoot}}</span>
<div class="live" style="margin:0"><button id="tbrowse" type="button">Browse...</button><button id="tdefault" type="button" hidden>Use the default folder</button><button id="ttype" type="button">Paste a path</button><button id="rescan" type="button">Scan again</button></div>
<div id="tmanual" hidden><input type="text" id="tpath" placeholder="Paste a folder path, for example D:\Sims Stuff" spellcheck="false" autocomplete="off"><button class="mv" style="margin:0" id="tuse" type="button">Use this folder</button></div>
<span class="note" id="tmsg"></span></div>
<details class="item" id="testbox" open hidden><summary>Waiting in your test folder: <span id="testn">0</span></summary><p class="note">These files are out of the game for now. Put one back to return it to its original folder in Downloads.</p><div id="testlist"></div></details>
{{else}}<div class="live"><span>The "Take out for testing" buttons appear when you open the report by running Grim Sweeper, and work while its window stays open.</span></div>{{end}}</div>
{{end}}

{{define "livejs"}}
<script>
var LIVE={{.Live}},TOKEN={{.Token}};
(function(){
if(!LIVE)return;
var GONE='Grim Sweeper is closed. Run it again to move files.';
function api(path,body){
return fetch(path,{method:body?'POST':'GET',headers:{'X-Token':TOKEN,'Content-Type':'application/json'},body:body?JSON.stringify(body):undefined})
.then(function(r){return r.json()},function(){return{ok:false,error:GONE}})
.catch(function(){return{ok:false,error:GONE}})}
var OUT='Take out for testing',BACK='Put back in Downloads';
var lines=[].slice.call(document.querySelectorAll('#mods .f[data-p], section[id^="guid"] .f[data-p], #dups .f[data-p]'));
function paint(p,moved){lines.forEach(function(l){if(l.dataset.p!==p)return;
l.classList.toggle('moved',moved);
var b=l.querySelector('.mv'),t=l.querySelector('.mvtag'),e=l.querySelector('.mverr');
if(e)e.remove();
b.textContent=moved?BACK:OUT;b.disabled=false;
if(moved&&!t){t=document.createElement('span');t.className='mvtag';t.textContent='Out for testing';l.insertBefore(t,b)}
if(!moved&&t)t.remove()})}
function showErr(l,msg){var e=l.querySelector('.mverr');if(!e){e=document.createElement('span');e.className='mverr';l.appendChild(e)}e.textContent=msg}
lines.forEach(function(l){var b=document.createElement('button');b.type='button';b.className='mv';b.textContent=OUT;
b.addEventListener('click',function(ev){ev.stopPropagation();var p=l.dataset.p,moved=l.classList.contains('moved');b.disabled=true;
api(moved?'/api/back':'/api/move',{p:p}).then(function(r){if(r.ok){paint(p,!moved);refresh()}else{b.disabled=false;showErr(l,r.error||'Something went wrong.')}})});
l.appendChild(b)});
var box=document.getElementById('testbox'),tl=document.getElementById('testlist');
var troot=document.getElementById('troot'),tmsg=document.getElementById('tmsg'),tdef=document.getElementById('tdefault');
function apply(r,first){var mv=r.moved||[];
troot.textContent=r.testRoot;tdef.hidden=!!r.isDefault;
if(first)mv.forEach(function(p){paint(p,true)});
document.getElementById('testn').textContent=mv.length;box.hidden=!mv.length;tl.innerHTML='';
mv.forEach(function(p){var d=document.createElement('div');d.className='f';d.textContent=p;
var b=document.createElement('button');b.type='button';b.className='mv';b.textContent=BACK;
b.addEventListener('click',function(){b.disabled=true;api('/api/back',{p:p}).then(function(x){
if(x.ok){paint(p,false);refresh()}else{b.disabled=false;showErr(d,x.error||'Something went wrong.')}})});
d.appendChild(b);tl.appendChild(d)})}
function refresh(first){api('/api/state').then(function(r){if(r.ok)apply(r,first)})}
refresh(true);
function say(t,bad){tmsg.textContent=t;tmsg.className='note'+(bad?' bad':'')}
function setRoot(dir){say('');return api('/api/testroot',{dir:dir}).then(function(r){
if(r.ok){lines.forEach(function(l){if(l.classList.contains('moved'))paint(l.dataset.p,false)});apply(r,true);
say(dir?'Done. I keep the mods in a folder named "'+r.folderName+'" inside the one you picked.':'Back to the default folder.');
document.getElementById('tmanual').hidden=true}
else{say(r.error||'Something went wrong.',true)}})}
var tb=document.getElementById('tbrowse');
tb.addEventListener('click',function(){tb.disabled=true;say('A folder window is opening. It may appear behind this browser window.');
api('/api/pick',{}).then(function(r){tb.disabled=false;
if(r.ok&&r.path){setRoot(r.path)}else if(r.ok){say('No folder picked, nothing changed.')}
else{say(r.error||GONE,true);if(r.manual)document.getElementById('tmanual').hidden=false}})});
document.getElementById('ttype').addEventListener('click',function(){var m=document.getElementById('tmanual');m.hidden=!m.hidden;if(!m.hidden)document.getElementById('tpath').focus()});
function useTyped(){var v=document.getElementById('tpath').value.trim();if(!v){say('Paste a folder path first.',true);return}setRoot(v)}
document.getElementById('tuse').addEventListener('click',useTyped);
document.getElementById('tpath').addEventListener('keydown',function(e){if(e.key==='Enter'){e.preventDefault();useTyped()}});
tdef.addEventListener('click',function(){setRoot('')});
// take out or put back several files, one after another
function pick(els,moved){var seen={},out=[];[].forEach.call(els,function(l){var p=l.dataset.p;if(seen[p])return;seen[p]=1;
if(l.classList.contains('moved')===moved)out.push(p)});return out}
function many(paths,out,btn,note){var label=btn.textContent,i=0,bad=0,firstErr='';
note.className='note';
if(!paths.length){note.textContent=out?'Nothing left to take out here.':'Nothing here is out for testing.';return}
btn.disabled=true;
(function next(){if(i>=paths.length){btn.disabled=false;btn.textContent=label;refresh();
note.textContent=(paths.length-bad)+(out?' taken out for testing.':' put back in Downloads.')+(bad?' '+bad+' could not be moved: '+firstErr:'');
if(bad)note.className='note bad';return}
var p=paths[i++];btn.textContent=(out?'Taking out ':'Putting back ')+i+' of '+paths.length+'...';
api(out?'/api/move':'/api/back',{p:p}).then(function(r){if(r.ok){paint(p,out)}else{bad++;firstErr=firstErr||r.error||''}next()})})()}
function bulkRow(host,before,scope,top,what){var row=document.createElement('div');row.className='bulk'+(top?' top':'');
var a=document.createElement('button'),b=document.createElement('button'),n=document.createElement('span');
a.type=b.type='button';a.className=b.className='mv';n.className='note';
a.textContent='Take out all '+what;b.textContent='Put all back';
a.addEventListener('click',function(){var ps=pick(scope(),false);
if(top&&ps.length&&!confirm('Take '+ps.length+' file'+(ps.length===1?'':'s')+' out of Downloads for testing? You can put them back at any time.'))return;
many(ps,true,a,n)});
b.addEventListener('click',function(){many(pick(scope(),true),false,b,n)});
row.appendChild(a);row.appendChild(b);row.appendChild(n);(before?before.parentNode:host).insertBefore(row,before||null);return row}
// "keep one": in every group leave the file in the last folder and take out the rest.
// A file that is the keeper of one group is never taken out because of another group.
function keepPlan(groups){var keep={},out={};
groups.forEach(function(g){var here=[];[].forEach.call(g,function(l){if(!l.classList.contains('moved')&&here.indexOf(l.dataset.p)<0)here.push(l.dataset.p)});
if(here.length<2)return;
var k=null,i;
for(i=here.length-1;i>=0;i--){if(keep[here[i]]){k=here[i];break}}
if(!k){for(i=here.length-1;i>=0;i--){if(!out[here[i]]){k=here[i];break}}}
if(!k){k=here[here.length-1];delete out[k]}
keep[k]=1;here.forEach(function(p){if(!keep[p])out[p]=1})});
return Object.keys(out)}
function keepBtn(row,groupsOf,top,dup){var k=document.createElement('button');k.type='button';k.className='mv keep';
k.textContent=top?'Keep one of each, take out the rest':'Keep the last one, take out the rest';
var note=row.querySelector('.note');
k.addEventListener('click',function(){var ps=keepPlan(groupsOf());
if(!ps.length){note.className='note';note.textContent=dup?'Nothing to do: every group here already has just one copy in Downloads.':'Nothing to do: every ID here already has just one file in Downloads.';return}
if(top&&!confirm('Take '+ps.length+' file'+(ps.length===1?'':'s')+' out for testing and leave one '+(dup?'copy of each file':'file per ID')+' in Downloads (the one in the last folder)? You can put them back at any time.'))return;
many(ps,true,k,note)});
row.insertBefore(k,row.firstChild)}
[].forEach.call(document.querySelectorAll('section[id^="guid"], #dups'),function(gsec){
if(!gsec.querySelector('.item'))return;
var auto=gsec.id!=='guidoth'; // different names are probably different objects: no automatic choice there
var items=[].slice.call(gsec.querySelectorAll('.item'));
var top=bulkRow(gsec,items[0],function(){return gsec.querySelectorAll('.f[data-p]')},true,'in this section');
var dup=gsec.id==='dups';
if(auto)keepBtn(top,function(){return items.map(function(it){return it.querySelectorAll('.f[data-p]')})},true,dup);
items.forEach(function(it){var fl=it.querySelectorAll('.f[data-p]');
if(auto&&fl.length){var t=document.createElement('span');t.className='staytag';t.textContent='last folder';var last=fl[fl.length-1];last.insertBefore(t,last.querySelector('.mv'))}
var row=bulkRow(it,null,function(){return it.querySelectorAll('.f[data-p]')},false,'in this group');
if(auto)keepBtn(row,function(){return[it.querySelectorAll('.f[data-p]')]},false,dup)})});
// "Empty packages": move them out to Grimsweeper_empty and back
(function(){var sec=document.getElementById('empty');if(!sec)return;
var ls=[].slice.call(sec.querySelectorAll('.f[data-e]'));if(!ls.length)return;
var OUTL='Move out',BACKL='Put back';
function setState(l,out,where){l.classList.toggle('moved',out);var b=l.querySelector('.mv'),t=l.querySelector('.mvtag'),n=l.querySelector('.etag');
b.textContent=out?BACKL:OUTL;b.disabled=false;var e=l.querySelector('.mverr');if(e)e.remove();
if(out&&!t){t=document.createElement('span');t.className='mvtag';t.textContent='Moved out';l.insertBefore(t,b)}
if(!out&&t)t.remove();
if(out){if(!n){n=document.createElement('span');n.className='note etag';n.style.display='block';n.style.fontFamily='var(--body)';l.appendChild(n)}n.textContent='Now in '+where+'.'}else if(n)n.remove()}
function go(l){var out=!l.classList.contains('moved'),b=l.querySelector('.mv');b.disabled=true;
return api(out?'/api/empty-move':'/api/empty-back',{p:l.dataset.e}).then(function(r){
if(r.ok){setState(l,out,r.movedTo);return true}
b.disabled=false;var m=(r.error||'Something went wrong.').replace('in the other folder',out?'in Grimsweeper_empty':'in Downloads');showErr(l,m.charAt(0).toUpperCase()+m.slice(1)+(/[.!]$/.test(m)?'':'.'));return false})}
ls.forEach(function(l){var b=document.createElement('button');b.type='button';b.className='mv';b.textContent=OUTL;
b.addEventListener('click',function(ev){ev.stopPropagation();go(l).then(hint)});l.appendChild(b)});
var row=document.createElement('div');row.className='bulk top';var a=document.createElement('button');a.type='button';a.className='mv keep';
var note=document.createElement('span');note.className='note';row.appendChild(a);row.appendChild(note);var fi=sec.querySelector('.item');(fi?fi.parentNode:sec).insertBefore(row,fi);
function left(){return ls.filter(function(l){return !l.classList.contains('moved')})}
function hint(){var n=left().length;a.textContent=n?'Move all out ('+n+')':'All moved out';a.disabled=!n}
hint();
a.addEventListener('click',function(){var todo=left();if(!todo.length)return;
if(!confirm('Move '+todo.length+' empty package'+(todo.length===1?'':'s')+' out of Downloads into the Grimsweeper_empty folder? They keep their folders, and you can put them back at any time.'))return;
a.disabled=true;var i=0,ok=0,bad=0;
(function next(){if(i>=todo.length){hint();note.className=bad?'note bad':'note';note.textContent=ok+' moved out'+(bad?', '+bad+' could not be moved (see the message under each one)':'')+'.';return}
a.textContent='Moving '+(i+1)+' of '+todo.length+'...';
go(todo[i++]).then(function(r){if(r)ok++;else bad++;next()})})()})})();
// "Not installed yet": unpack archives in place and put them away
(function(){var sec=document.getElementById('notinst');if(!sec)return;
var arch=[].filter.call(sec.querySelectorAll('.f[data-a]'),function(l){return /\.(zip|rar|7z)$/i.test(l.dataset.a)});
if(!arch.length)return;
function done(l,r){l.classList.add('moved');var b=l.querySelector('.mv');if(b)b.remove();b=null;
var t=document.createElement('span');t.className='mvtag good';t.textContent='Unzipped';l.insertBefore(t,b||null);
var n=document.createElement('span');n.className='note';n.style.display='block';n.style.fontFamily='var(--body)';
n.textContent=r.added+(r.added===1?' file':' files')+' added'+(r.skipped?', '+r.skipped+(r.skipped===1?' already in Downloads and kept as it was':' already in Downloads and kept as they were')+(r.skipNames&&r.skipNames.length?' ('+r.skipNames.join(', ')+(r.skipped>r.skipNames.length?', ...':'')+')':''):'')+'. Archive moved to '+r.movedTo+'.';l.appendChild(n)}
function one(l){var b=l.querySelector('.mv');if(b){b.disabled=true;b.textContent='Unzipping...'}
var e=l.querySelector('.mverr');if(e)e.remove();
return api('/api/unzip',{p:l.dataset.a}).then(function(r){if(r.ok){done(l,r);return true}
if(b){b.disabled=false;b.textContent='Unzip here'}var m=r.error||'Something went wrong.';showErr(l,m.charAt(0).toUpperCase()+m.slice(1)+(/[.!]$/.test(m)?'':'.'));return false})}
arch.forEach(function(l){var b=document.createElement('button');b.type='button';b.className='mv';b.textContent='Unzip here';
b.addEventListener('click',function(ev){ev.stopPropagation();one(l).then(function(){refreshHint()})});l.appendChild(b)});
var row=document.createElement('div');row.className='bulk top';var a=document.createElement('button');a.type='button';a.className='mv keep';
var note=document.createElement('span');note.className='note';row.appendChild(a);row.appendChild(note);
var first=sec.querySelector('.item');(first?first.parentNode:sec).insertBefore(row,first);
function left(){return arch.filter(function(l){return !l.classList.contains('moved')})}
function refreshHint(){var n=left().length;a.textContent=n?'Unzip all ('+n+')':'All unzipped';a.disabled=!n;
if(!n){note.className='note';note.textContent='Done. Press "Scan again" to check the new files.'}}
refreshHint();
a.addEventListener('click',function(){var todo=left();if(!todo.length)return;
if(!confirm('Unzip '+todo.length+' archive'+(todo.length===1?'':'s')+' where '+(todo.length===1?'it is':'they are')+'? Files you already have are never replaced, and each archive is moved to the Grimsweeper_rars folder afterwards.'))return;
a.disabled=true;var i=0,ok=0,bad=0;
(function next(){if(i>=todo.length){refreshHint();note.className=bad?'note bad':'note';
note.textContent=ok+' unzipped'+(bad?', '+bad+' could not be unzipped (see the message under each one)':'')+'. Press "Scan again" to check the new files.';return}
a.textContent='Unzipping '+(i+1)+' of '+todo.length+'...';
one(todo[i++]).then(function(r){if(r)ok++;else bad++;next()})})()})})();
// "Not installed yet": open .Sims2Pack files in the Clean Installer, then tidy up
(function(){var sec=document.getElementById('notinst');if(!sec)return;
var packs=[].filter.call(sec.querySelectorAll('.f[data-a]'),function(l){return /\.sims2pack$/i.test(l.dataset.a)});
if(!packs.length)return;
var LAB='Install with Clean Installer',SYS='var(--body)';
function info(l,text){var n=l.querySelector('.pnote');if(!n){n=document.createElement('span');n.className='note pnote';n.style.display='block';n.style.fontFamily=SYS;l.appendChild(n)}n.textContent=text}
function finish(l,label,text){l.classList.add('moved');[].forEach.call(l.querySelectorAll('.mv'),function(b){b.remove()});
var t=document.createElement('span');t.className='mvtag good';t.textContent=label;l.appendChild(t);info(l,text)}
function n(c,w){return c+' '+w+(c===1?'':'s')}
function away(l){return api('/api/s2p-away',{p:l.dataset.a}).then(function(r){
if(r.ok){finish(l,'Put away','Pack moved to '+r.movedTo+'.')}else{showErr(l,r.error||'Something went wrong.')}hint()})}
function one(l){var b=l.querySelector('.mv');b.disabled=true;b.dataset.busy='1';b.textContent='Waiting for the Clean Installer window...';info(l,'If Windows asks for permission to open the Clean Installer, choose Yes.');
var e=l.querySelector('.mverr');if(e)e.remove();
return api('/api/s2p-install',{p:l.dataset.a}).then(function(r){
if(!r.ok){b.disabled=false;delete b.dataset.busy;b.textContent=LAB;var p0=l.querySelector('.pnote');if(p0)p0.textContent='';var m=r.error||'Something went wrong.';showErr(l,m.charAt(0).toUpperCase()+m.slice(1)+(/[.!]$/.test(m)?'':'.'));return 'bad'}
if(r.installed>0){var parts=[];
if(r.placed)parts.push(n(r.placed,'package')+' moved next to where the pack was ('+r.placedIn+')');
if(r.stayed)parts.push(n(r.stayed,'package')+' left loose in Downloads');
(r.elsewhere||[]).forEach(function(x){parts.push(x)});
var pn=l.querySelector('.pnote');if(pn)pn.textContent='';
finish(l,'Installed',n(r.installed,'new file')+(parts.length?': '+parts.join(', '):'')+'. Pack moved to '+r.movedTo+'.');return 'ok'}
b.disabled=false;delete b.dataset.busy;b.textContent=LAB;
info(l,(r.quick?'The Clean Installer closed right away and nothing new appeared. ':'Nothing new appeared in Downloads, Teleport, LotCatalog or SavedSims, so the pack stays here. ')+'If you did install it, use "Put the pack away".');
if(!l.querySelector('.awaybtn')){var a2=document.createElement('button');a2.type='button';a2.className='mv awaybtn';a2.textContent='Put the pack away';
a2.addEventListener('click',function(ev){ev.stopPropagation();a2.disabled=true;away(l)});l.insertBefore(a2,l.querySelector('.pnote'))}
return 'none'})}
packs.forEach(function(l){var b=document.createElement('button');b.type='button';b.className='mv';b.textContent=LAB;
b.addEventListener('click',function(ev){ev.stopPropagation();one(l).then(hint)});l.appendChild(b)});
var cfg=document.createElement('div');cfg.className='folder';cfg.innerHTML='<span class="lab">Sims2Pack Clean Installer:</span><span id="ciexe" style="display:block;font-family:var(--mono);word-break:break-all;margin:2px 0 8px;font-weight:600"></span><div class="live" style="margin:0"><button id="cichange" type="button">Change folder</button></div><div id="cimanual" hidden style="display:none;gap:8px;flex-wrap:wrap;margin-top:8px"><input type="text" id="cipath" placeholder="Paste the Clean Installer folder, for example D:\\Sims 2 Clean Installer" spellcheck="false" autocomplete="off" style="flex:1;min-width:220px;padding:6px 10px;border-radius:8px;border:1px solid var(--line);background:var(--bg);color:var(--ink);font-size:13px"><button class="mv" style="margin:0" id="ciuse" type="button">Use this folder</button></div><span class="note" id="cimsg" style="display:block;margin-top:6px"></span>';
var first=sec.querySelector('.item');(first?first.parentNode:sec).insertBefore(cfg,first);
var ready=false;
function hint(){packs.forEach(function(l){var b=l.querySelector('.mv:not(.awaybtn)');if(b&&!b.dataset.busy)b.disabled=!ready})}
function showCI(r){ready=!!r.exe;document.getElementById('ciexe').textContent=r.exe||'Not found';
var m=document.getElementById('cimsg');m.textContent=r.exe?'':(r.problem||'');m.className='note'+(r.exe?'':' bad');m.style.color=r.exe?'':'#c40000';hint()}
api('/api/ci').then(function(r){if(r.ok)showCI(r)});
document.getElementById('cichange').addEventListener('click',function(){var m=document.getElementById('cimanual');var open=m.style.display==='none';m.hidden=!open;m.style.display=open?'flex':'none';if(open)document.getElementById('cipath').focus()});
function useCI(){var v=document.getElementById('cipath').value.trim();
api('/api/ci',{dir:v}).then(function(r){if(r.ok){showCI(r);var m=document.getElementById('cimanual');m.hidden=true;m.style.display='none'}
else{var m2=document.getElementById('cimsg');m2.textContent=r.error||'Something went wrong.';m2.style.color='#c40000'}})}
document.getElementById('ciuse').addEventListener('click',useCI);
document.getElementById('cipath').addEventListener('keydown',function(e){if(e.key==='Enter'){e.preventDefault();useCI()}});
hint();
})();
var qb=document.getElementById('gsquit');
if(qb)qb.addEventListener('click',function(){qb.disabled=true;api('/api/quit',{}).then(function(){document.body.innerHTML='<div class="wrap"><p class="closed">Grim Sweeper is closed. You can close this tab now.</p></div>'})});
var rs=document.getElementById('rescan');
rs.addEventListener('click',function(){rs.disabled=true;rs.textContent='Scanning...';
api('/api/rescan',{}).then(function(r){if(r.ok){location.reload()}else{rs.disabled=false;rs.textContent='Scan again';alert(r.error||GONE)}})});
})();
</script>
{{end}}`
~~~~

## server.go

SHA-256: `a2e230c49acf56969189bc386c67bdbfaa1b5014a45f289b745ed6593faf43ed`

~~~~go
package main

import (
	"crypto/rand"
	"encoding/hex"
	"encoding/json"
	"errors"
	"fmt"
	"io"
	"io/fs"
	"net"
	"net/http"
	"os"
	"path/filepath"
	"sort"
	"strings"
	"sync"
	"time"
)

const testFolderName = "Grimsweeper_Mods tested out"
const emptyFolderName = "Grimsweeper_empty"

func defaultEmptyRoot(root string) string { return filepath.Join(filepath.Dir(root), emptyFolderName) }

const oldTestFolderName = "Mods to Test" // name used before version 0.9

// liveServer shows the report from the running program so that buttons in the
// report can ask it to move a file. It listens on this computer only.
type liveServer struct {
	root      string     // the Downloads folder
	testRoot  string     // folder that receives files taken out for testing
	rarsRoot  string     // folder that receives unpacked archives
	emptyRoot string     // folder that receives empty packages
	packsRoot string     // folder that receives installed .Sims2Pack files
	ciMu      sync.Mutex // one Clean Installer window at a time
	token     string
	host      string
	mu        sync.Mutex
	html      []byte // the report, nil until the first scan is done
	out       string // where the saved copy of the report goes

	// first scan, started from the welcome screen
	stMu   sync.Mutex
	phase  string // "idle", "scanning", "done" or "error"
	lines  []string
	errMsg string
}

func newToken() string {
	b := make([]byte, 16)
	rand.Read(b)
	return hex.EncodeToString(b)
}

// ---- remembered settings ------------------------------------------------------

type settings struct {
	TestRoots      map[string]string `json:"testRoots"`                // Downloads folder -> test folder
	CleanInstaller string            `json:"cleanInstaller,omitempty"` // folder or program picked by the person
	Lang           string            `json:"lang,omitempty"`           // "en", "es", "pt", "fr", "de" or "it", picked in the report
}

func settingsPath() string {
	dir, err := os.UserConfigDir()
	if err != nil {
		return ""
	}
	return filepath.Join(dir, "GrimSweeper", "settings.json")
}

func loadSettings() settings {
	s := settings{TestRoots: map[string]string{}}
	if p := settingsPath(); p != "" {
		if b, err := os.ReadFile(p); err == nil {
			json.Unmarshal(b, &s)
		}
	}
	if s.TestRoots == nil {
		s.TestRoots = map[string]string{}
	}
	return s
}

func saveTestRoot(root, testRoot string) {
	p := settingsPath()
	if p == "" {
		return
	}
	s := loadSettings()
	if testRoot == "" {
		delete(s.TestRoots, root)
	} else {
		s.TestRoots[root] = testRoot
	}
	if b, err := json.MarshalIndent(s, "", "  "); err == nil {
		os.MkdirAll(filepath.Dir(p), 0o755)
		os.WriteFile(p, b, 0o644)
	}
}

func saveCleanInstaller(path string) {
	p := settingsPath()
	if p == "" {
		return
	}
	s := loadSettings()
	s.CleanInstaller = path
	if b, err := json.MarshalIndent(s, "", "  "); err == nil {
		os.MkdirAll(filepath.Dir(p), 0o755)
		os.WriteFile(p, b, 0o644)
	}
}

func saveLang(l string) {
	p := settingsPath()
	if p == "" {
		return
	}
	s := loadSettings()
	s.Lang = l
	if b, err := json.MarshalIndent(s, "", "  "); err == nil {
		os.MkdirAll(filepath.Dir(p), 0o755)
		os.WriteFile(p, b, 0o644)
	}
}

func defaultTestRoot(root string) string { return filepath.Join(filepath.Dir(root), testFolderName) }

// inside reports whether child is the same folder as parent or lies within it.
func inside(parent, child string) bool {
	rel, err := filepath.Rel(parent, child)
	if err != nil {
		return false
	}
	return rel == "." || (rel != ".." && !strings.HasPrefix(rel, ".."+string(filepath.Separator)) && !filepath.IsAbs(rel))
}

// resolveTestRoot turns a folder the person picked into the folder to use.
// The files always live in a folder with Grim Sweeper's own name, so other
// packages that happen to sit in the picked folder are never touched.
func resolveTestRoot(root, picked string) (string, error) {
	picked = strings.Trim(strings.TrimSpace(picked), `"'`)
	if picked == "" {
		return "", errors.New("no folder chosen")
	}
	abs, err := filepath.Abs(picked)
	if err != nil || !filepath.IsAbs(abs) {
		return "", errors.New("that is not a full folder path")
	}
	st, err := os.Stat(abs)
	if err != nil || !st.IsDir() {
		return "", errors.New("that folder does not exist")
	}
	target := abs
	if !strings.EqualFold(filepath.Base(abs), testFolderName) {
		target = filepath.Join(abs, testFolderName)
	}
	if inside(root, target) {
		return "", errors.New("that folder is inside Downloads, so the game would still load the mods. Pick a folder outside Downloads")
	}
	if inside(target, root) {
		return "", errors.New("that folder contains your Downloads folder. Pick a different one")
	}
	return target, nil
}

// ---- moving files -------------------------------------------------------------

// safeRel turns a path from the report into a clean relative path, or fails.
func safeRel(p string) (string, error) {
	if p == "" || strings.ContainsRune(p, 0) {
		return "", errors.New("empty path")
	}
	c := filepath.Clean(filepath.FromSlash(p))
	if filepath.IsAbs(c) || filepath.VolumeName(c) != "" || strings.HasPrefix(c, string(filepath.Separator)) {
		return "", errors.New("not a relative path")
	}
	for _, part := range strings.Split(c, string(filepath.Separator)) {
		if part == ".." || part == "." || part == "" {
			return "", errors.New("not a path inside the folder")
		}
	}
	if !strings.EqualFold(filepath.Ext(c), ".package") {
		return "", errors.New("only .package files can be moved")
	}
	return c, nil
}

func exists(p string) bool {
	_, err := os.Lstat(p)
	return err == nil
}

// copyThenRemove is used when the two folders are on different drives.
func copyThenRemove(src, dst string, mode fs.FileMode) error {
	in, err := os.Open(src)
	if err != nil {
		return err
	}
	out, err := os.OpenFile(dst, os.O_WRONLY|os.O_CREATE|os.O_EXCL, mode.Perm())
	if err != nil {
		in.Close()
		return err
	}
	n, err := io.Copy(out, in)
	in.Close()
	if err == nil {
		err = out.Sync()
	}
	if cerr := out.Close(); err == nil {
		err = cerr
	}
	if st, e := os.Stat(src); err == nil && (e != nil || st.Size() != n) {
		err = errors.New("the copy did not match the original")
	}
	if err != nil {
		os.Remove(dst) // drop the partial copy, the original is untouched
		return err
	}
	return os.Remove(src)
}

// moveFile moves one file between the two folders, keeping its relative path.
// It never overwrites anything.
func moveFile(fromRoot, toRoot, rel string) error {
	src := filepath.Join(fromRoot, rel)
	dst := filepath.Join(toRoot, rel)
	st, err := os.Lstat(src)
	if err != nil {
		return errors.New("the file is no longer there")
	}
	if !st.Mode().IsRegular() {
		return errors.New("that is not a normal file")
	}
	if exists(dst) {
		return errors.New("a file with this name is already in the other folder, nothing was moved")
	}
	if err := os.MkdirAll(filepath.Dir(dst), 0o755); err != nil {
		return err
	}
	if err := os.Rename(src, dst); err != nil {
		if err2 := copyThenRemove(src, dst, st.Mode()); err2 != nil {
			return fmt.Errorf("could not move the file (%v). Is the game or another program using it?", err2)
		}
	}
	return nil
}

// pruneEmpty removes empty folders left behind inside the test folder only.
func pruneEmpty(testRoot, rel string) {
	dir := filepath.Dir(filepath.Join(testRoot, rel))
	for len(dir) > len(testRoot) && strings.HasPrefix(dir, testRoot) {
		if err := os.Remove(dir); err != nil { // fails when not empty, which is what we want
			return
		}
		dir = filepath.Dir(dir)
	}
}

func (s *liveServer) movedList() []string {
	var out []string
	filepath.WalkDir(s.testRoot, func(p string, d fs.DirEntry, err error) error {
		if err != nil || d.IsDir() {
			return nil
		}
		if strings.EqualFold(filepath.Ext(p), ".package") {
			if rel, e := filepath.Rel(s.testRoot, p); e == nil {
				out = append(out, filepath.ToSlash(rel))
			}
		}
		return nil
	})
	sort.Strings(out)
	return out
}

func (s *liveServer) render(rep *Report) error {
	rep.Live, rep.Token, rep.TestRoot, rep.RarsRoot, rep.EmptyRoot, rep.PacksRoot = true, s.token, s.testRoot, s.rarsRoot, s.emptyRoot, s.packsRoot
	html, err := render(rep)
	if err != nil {
		return err
	}
	s.html = html
	return nil
}

// firstScan runs the scan started from the welcome screen.
func (s *liveServer) firstScan() {
	say := func(line string) {
		fmt.Println(line)
		s.stMu.Lock()
		s.lines = append(s.lines, line)
		s.stMu.Unlock()
	}
	say(T("Checking:") + " " + s.root)
	rep, err := scan(s.root, say)
	if err == nil {
		s.mu.Lock()
		err = s.render(rep)
		s.mu.Unlock()
	}
	if err == nil {
		fmt.Printf(T("\nDone in %s. %d packages checked.\n"), rep.Elapsed, rep.Packages)
		if dest, e := saveReport(s.out, rep); e == nil {
			fmt.Println(T("Report saved to:"), dest)
		} else {
			fmt.Println(T("I could not save the report:"), e)
		}
	}
	s.stMu.Lock()
	if err != nil {
		s.phase, s.errMsg = "error", err.Error()
		fmt.Println(T("Something went wrong:"), err)
	} else {
		s.phase = "done"
	}
	s.stMu.Unlock()
}

func (s *liveServer) rescan() error {
	rep, err := scan(s.root, func(string) {})
	if err != nil {
		return err
	}
	return s.render(rep)
}

func (s *liveServer) state() map[string]any {
	return map[string]any{"ok": true, "moved": s.movedList(), "testRoot": s.testRoot,
		"isDefault": s.testRoot == defaultTestRoot(s.root), "folderName": testFolderName}
}

func (s *liveServer) handler() http.Handler {
	mux := http.NewServeMux()
	reply := func(w http.ResponseWriter, code int, v any) {
		w.Header().Set("Content-Type", "application/json")
		w.Header().Set("Cache-Control", "no-store")
		w.WriteHeader(code)
		json.NewEncoder(w).Encode(v)
	}
	fail := func(w http.ResponseWriter, code int, msg string) {
		reply(w, code, map[string]any{"ok": false, "error": msg})
	}
	// guard checks every request. lock=false is for the folder window, which
	// stays open for a while and must not block the other buttons.
	guard := func(post, lock bool, fn func(w http.ResponseWriter, r *http.Request)) http.HandlerFunc {
		return func(w http.ResponseWriter, r *http.Request) {
			if r.Host != s.host && r.Host != "localhost"+s.host[strings.LastIndex(s.host, ":"):] {
				fail(w, http.StatusForbidden, "wrong host")
				return
			}
			if r.Header.Get("X-Token") != s.token {
				fail(w, http.StatusForbidden, "this report is out of date, close it and run Grim Sweeper again")
				return
			}
			if post && r.Method != http.MethodPost {
				fail(w, http.StatusMethodNotAllowed, "wrong method")
				return
			}
			if lock {
				s.mu.Lock()
				defer s.mu.Unlock()
			}
			fn(w, r)
		}
	}
	readBody := func(r *http.Request) (p, dir string, err error) {
		var body struct {
			P   string `json:"p"`
			Dir string `json:"dir"`
		}
		r.Body = http.MaxBytesReader(nil, r.Body, 1<<16)
		if err := json.NewDecoder(r.Body).Decode(&body); err != nil {
			return "", "", errors.New("bad request")
		}
		return body.P, body.Dir, nil
	}
	readPath := func(r *http.Request) (string, error) {
		p, _, err := readBody(r)
		if err != nil {
			return "", err
		}
		return safeRel(p)
	}

	mux.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		if r.URL.Path != "/" || r.Host != s.host {
			http.NotFound(w, r)
			return
		}
		s.mu.Lock()
		page := s.html
		s.mu.Unlock()
		if page == nil {
			s.stMu.Lock()
			st := s.phase
			s.stMu.Unlock()
			var err error
			page, err = renderWelcome(welcomeData{Root: s.root, Token: s.token, Lang: uiLang, Version: version, State: st})
			if err != nil {
				http.Error(w, err.Error(), 500)
				return
			}
		}
		w.Header().Set("Content-Type", "text/html; charset=utf-8")
		w.Header().Set("Cache-Control", "no-store")
		w.Write(page)
	})
	mux.HandleFunc("/api/state", guard(false, true, func(w http.ResponseWriter, r *http.Request) {
		reply(w, 200, s.state())
	}))
	mux.HandleFunc("/api/move", guard(true, true, func(w http.ResponseWriter, r *http.Request) {
		rel, err := readPath(r)
		if err == nil {
			err = moveFile(s.root, s.testRoot, rel)
		}
		if err != nil {
			fail(w, 400, err.Error())
			return
		}
		fmt.Println(T("Taken out for testing:"), filepath.ToSlash(rel))
		reply(w, 200, map[string]any{"ok": true})
	}))
	mux.HandleFunc("/api/back", guard(true, true, func(w http.ResponseWriter, r *http.Request) {
		rel, err := readPath(r)
		if err == nil {
			err = moveFile(s.testRoot, s.root, rel)
		}
		if err != nil {
			fail(w, 400, err.Error())
			return
		}
		pruneEmpty(s.testRoot, rel)
		fmt.Println(T("Put back in Downloads:"), filepath.ToSlash(rel))
		reply(w, 200, map[string]any{"ok": true})
	}))
	mux.HandleFunc("/api/rescan", guard(true, true, func(w http.ResponseWriter, r *http.Request) {
		fmt.Println(T("Scanning again..."))
		if err := s.rescan(); err != nil {
			fail(w, 500, err.Error())
			return
		}
		reply(w, 200, map[string]any{"ok": true})
	}))
	// moves an empty package out of Downloads, keeping its folder path
	mux.HandleFunc("/api/empty-move", guard(true, true, func(w http.ResponseWriter, r *http.Request) {
		rel, err := readPath(r)
		if err == nil {
			err = moveFile(s.root, s.emptyRoot, rel)
		}
		if err != nil {
			fail(w, 400, err.Error())
			return
		}
		fmt.Println(T("Empty package moved out:"), filepath.ToSlash(rel))
		reply(w, 200, map[string]any{"ok": true, "movedTo": filepath.ToSlash(filepath.Join(emptyFolderName, rel))})
	}))
	mux.HandleFunc("/api/empty-back", guard(true, true, func(w http.ResponseWriter, r *http.Request) {
		rel, err := readPath(r)
		if err == nil {
			err = moveFile(s.emptyRoot, s.root, rel)
		}
		if err != nil {
			fail(w, 400, err.Error())
			return
		}
		pruneEmpty(s.emptyRoot, rel)
		fmt.Println(T("Empty package put back:"), filepath.ToSlash(rel))
		reply(w, 200, map[string]any{"ok": true})
	}))
	// unpacks one archive into its own folder and puts the archive away
	mux.HandleFunc("/api/unzip", guard(true, true, func(w http.ResponseWriter, r *http.Request) {
		p, _, err := readBody(r)
		var rel string
		if err == nil {
			rel, err = safeArchiveRel(p)
		}
		if err != nil {
			fail(w, 400, err.Error())
			return
		}
		res, err := unpackArchive(s.root, s.rarsRoot, rel)
		if err != nil {
			msg := err.Error()
			if res != nil && res.Added > 0 {
				msg = fmt.Sprintf("%d files were unpacked, then: %s", res.Added, msg)
			}
			fail(w, 400, msg)
			return
		}
		fmt.Printf(T("Unzipped %s: %s added, %d already there. Archive moved to %s\n"), filepath.ToSlash(rel), plural(res.Added, T("file")), res.Skipped, res.MovedTo)
		reply(w, 200, map[string]any{"ok": true, "added": res.Added, "skipped": res.Skipped, "skipNames": res.SkipNames, "movedTo": res.MovedTo, "tool": res.Tool})
	}))
	// where the Sims2Pack Clean Installer is. POST with "dir" changes it.
	mux.HandleFunc("/api/ci", guard(false, true, func(w http.ResponseWriter, r *http.Request) {
		if r.Method == http.MethodPost {
			_, dir, err := readBody(r)
			if err != nil {
				fail(w, 400, err.Error())
				return
			}
			dir = strings.Trim(strings.TrimSpace(dir), `"'`)
			if dir != "" {
				if _, err := findCleanInstaller(dir); err != nil {
					fail(w, 400, err.Error())
					return
				}
			}
			saveCleanInstaller(dir)
		}
		exe, err := findCleanInstaller(loadSettings().CleanInstaller)
		msg := ""
		if err != nil {
			msg = err.Error()
		}
		reply(w, 200, map[string]any{"ok": true, "exe": exe, "problem": msg})
	}))
	// opens one .Sims2Pack in the Clean Installer and waits for its window to close
	mux.HandleFunc("/api/s2p-install", guard(true, false, func(w http.ResponseWriter, r *http.Request) {
		p, _, err := readBody(r)
		var rel string
		if err == nil {
			rel, err = safePackRel(p)
		}
		var exe string
		if err == nil {
			exe, err = findCleanInstaller(loadSettings().CleanInstaller)
		}
		if err != nil {
			fail(w, 400, err.Error())
			return
		}
		if !s.ciMu.TryLock() {
			fail(w, 400, "a Clean Installer window is already open. Finish with that one first")
			return
		}
		defer s.ciMu.Unlock()
		fmt.Println(T("Opening in the Clean Installer:"), filepath.ToSlash(rel))
		res, err := installPack(s.root, s.packsRoot, exe, rel)
		if err != nil {
			fail(w, 400, err.Error())
			return
		}
		if res.Installed > 0 {
			fmt.Printf(T("Installed %s: %d new, pack moved to %s\n"), filepath.ToSlash(rel), res.Installed, res.MovedTo)
		}
		reply(w, 200, map[string]any{"ok": true, "installed": res.Installed, "placed": res.Placed, "placedIn": res.PlacedIn, "stayed": res.Stayed, "elsewhere": res.Elsewhere, "movedTo": res.MovedTo, "quick": res.Quick})
	}))
	// puts a .Sims2Pack away without installing it (it was installed by hand)
	mux.HandleFunc("/api/s2p-away", guard(true, true, func(w http.ResponseWriter, r *http.Request) {
		p, _, err := readBody(r)
		var rel, moved string
		if err == nil {
			rel, err = safePackRel(p)
		}
		if err == nil {
			moved, err = putPackAway(s.root, s.packsRoot, rel)
		}
		if err != nil {
			fail(w, 400, err.Error())
			return
		}
		fmt.Println(T("Pack put away:"), filepath.ToSlash(rel))
		reply(w, 200, map[string]any{"ok": true, "movedTo": moved})
	}))
	// opens the system's folder window and returns what was picked
	mux.HandleFunc("/api/pick", guard(true, false, func(w http.ResponseWriter, r *http.Request) {
		s.mu.Lock()
		start := filepath.Dir(s.testRoot)
		s.mu.Unlock()
		path, err := pickFolder(start)
		if err != nil {
			reply(w, 200, map[string]any{"ok": false, "manual": true, "error": "I could not open the folder window here. Paste the folder path below."})
			return
		}
		reply(w, 200, map[string]any{"ok": true, "path": path})
	}))
	// "Close Grim Sweeper": the program ends (the Mac app has no window to close)
	mux.HandleFunc("/api/quit", guard(true, false, func(w http.ResponseWriter, r *http.Request) {
		reply(w, 200, map[string]any{"ok": true})
		go func() {
			time.Sleep(400 * time.Millisecond)
			os.Exit(0)
		}()
	}))
	// the button on the welcome screen: start the first scan
	mux.HandleFunc("/api/start", guard(true, false, func(w http.ResponseWriter, r *http.Request) {
		var body struct {
			Lang string `json:"lang"`
		}
		r.Body = http.MaxBytesReader(nil, r.Body, 1<<10)
		json.NewDecoder(r.Body).Decode(&body)
		if validLang(body.Lang) {
			uiLang = body.Lang
			saveLang(body.Lang)
		}
		s.stMu.Lock()
		if s.phase == "scanning" || s.phase == "done" {
			s.stMu.Unlock()
			reply(w, 200, map[string]any{"ok": true})
			return
		}
		s.phase, s.lines, s.errMsg = "scanning", nil, ""
		s.stMu.Unlock()
		go s.firstScan()
		reply(w, 200, map[string]any{"ok": true})
	}))
	mux.HandleFunc("/api/progress", guard(false, false, func(w http.ResponseWriter, r *http.Request) {
		s.stMu.Lock()
		defer s.stMu.Unlock()
		reply(w, 200, map[string]any{"ok": true, "state": s.phase, "lines": s.lines, "error": s.errMsg})
	}))
	// remembers the language picked in the report, for the window and the next report
	mux.HandleFunc("/api/lang", guard(true, true, func(w http.ResponseWriter, r *http.Request) {
		var body struct {
			Lang string `json:"lang"`
		}
		r.Body = http.MaxBytesReader(nil, r.Body, 1<<10)
		if err := json.NewDecoder(r.Body).Decode(&body); err != nil || !validLang(body.Lang) {
			fail(w, 400, "bad request")
			return
		}
		uiLang = body.Lang
		saveLang(body.Lang)
		reply(w, 200, map[string]any{"ok": true})
	}))
	// sets the test folder. An empty "dir" goes back to the default.
	mux.HandleFunc("/api/testroot", guard(true, true, func(w http.ResponseWriter, r *http.Request) {
		_, dir, err := readBody(r)
		if err != nil {
			fail(w, 400, err.Error())
			return
		}
		target := defaultTestRoot(s.root)
		if strings.TrimSpace(dir) != "" {
			if target, err = resolveTestRoot(s.root, dir); err != nil {
				fail(w, 400, err.Error())
				return
			}
		}
		if target != s.testRoot {
			if n := len(s.movedList()); n > 0 {
				fail(w, 400, fmt.Sprintf("%d mod(s) are still waiting in the current folder. Put them back first, then change the folder.", n))
				return
			}
			s.testRoot = target
			if target == defaultTestRoot(s.root) {
				saveTestRoot(s.root, "")
			} else {
				saveTestRoot(s.root, target)
			}
			fmt.Println(T("Test folder is now:"), target)
		}
		reply(w, 200, s.state())
	}))
	return mux
}

// startLive begins serving the report on this computer only and returns its address.
// startLive serves the welcome screen; the report follows after the first scan.
func startLive(root, out string) (*liveServer, string, error) {
	var ln net.Listener
	var err error
	for port := 27272; port < 27277; port++ {
		ln, err = net.Listen("tcp", fmt.Sprintf("127.0.0.1:%d", port))
		if err == nil {
			break
		}
	}
	if err != nil {
		return nil, "", err
	}
	s := &liveServer{root: root, testRoot: defaultTestRoot(root), rarsRoot: defaultRarsRoot(root), emptyRoot: defaultEmptyRoot(root), packsRoot: defaultPacksRoot(root), token: newToken(), host: ln.Addr().String(), out: out, phase: "idle"}
	if saved := loadSettings().TestRoots[root]; saved != "" && !inside(root, saved) && !inside(saved, root) {
		s.testRoot = saved
	} else {
		// the default folder had another name before version 0.9: carry it over
		old := filepath.Join(filepath.Dir(root), oldTestFolderName)
		if st, e := os.Stat(old); e == nil && st.IsDir() && !exists(s.testRoot) {
			if os.Rename(old, s.testRoot) == nil {
				fmt.Printf(T("Renamed your %q folder to %q.\n"), oldTestFolderName, testFolderName)
			} else {
				s.testRoot = old
			}
		}
	}
	adoptOldPacksFolder(root)
	go http.Serve(ln, s.handler())
	return s, "http://" + s.host + "/", nil
}

func plural(n int, word string) string {
	if n == 1 {
		return "1 " + word
	}
	switch {
	case word == "Datei":
		return fmt.Sprintf("%d Dateien", n)
	case word == "file" && uiLang == "it":
		return fmt.Sprintf("%d file", n)
	}
	return fmt.Sprintf("%d %ss", n, word)
}
~~~~

## welcome.go

SHA-256: `21a54317488a7745bb8d93f561beffa6d39d484eac47692ea8689130246af775`

~~~~go
package main

// The first screen: pick a language, read that nothing will be touched, and
// press the button. Only then does the scan start.

import (
	"bytes"
	"html/template"
)

type welcomeData struct {
	Root, Token, Lang, Version, State string
}

func renderWelcome(d welcomeData) ([]byte, error) {
	t, err := template.New("w").Funcs(funcs).Parse(welcomeTmpl)
	if err != nil {
		return nil, err
	}
	var b bytes.Buffer
	if err := t.Execute(&b, d); err != nil {
		return nil, err
	}
	return b.Bytes(), nil
}

const welcomeTmpl = `<!DOCTYPE html>
<html lang="en"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Grim Sweeper</title>
<link rel="icon" type="image/png" href="{{icon}}">
<style>
:root{--bg:#212121;--card:#2a2a2a;--ink:#f6fcfd;--muted:#b4babb;--line:#3c3c3c;--red:#e70000;--pink:#ffc1d7;--dark:#212121;
--body:"GS Civet","Arial Narrow","Segoe UI",system-ui,sans-serif;--title:"GS Engravers","Old English Text MT",Georgia,serif;color-scheme:dark}
{{fonts}}
*{box-sizing:border-box}
html,body{margin:0;min-height:100%;background:var(--bg);color:var(--ink);font:18px/1.5 var(--body)}
.page{min-height:100vh;display:flex;align-items:center;justify-content:center;padding:28px 18px}
.box{width:100%;max-width:640px;text-align:center}
.top{display:flex;justify-content:flex-end;margin:0 0 6px}
.langpick{display:flex;align-items:center;gap:8px;color:var(--muted);font-size:15px}
.langpick select{background:var(--card);color:var(--ink);border:1px solid var(--line);border-radius:8px;padding:6px 12px;font:inherit;font-size:16px;cursor:pointer}
.langpick select:hover{border-color:var(--pink)}
.logo{width:170px;height:170px;filter:drop-shadow(0 6px 22px rgba(231,0,0,.4))}
h1{font:400 58px/1.05 var(--title);margin:10px 0 2px}
.tag{color:var(--pink);letter-spacing:.06em;text-transform:uppercase;font-size:16px;margin:0 0 26px}
.card{background:var(--card);border:1px solid var(--line);border-top:4px solid var(--red);border-radius:14px;padding:24px 26px;text-align:left}
h2{font:400 36px/1.15 var(--title);color:var(--red);margin:0 0 10px;text-align:center}
p{margin:0 0 12px}
.path{display:block;color:var(--pink);word-break:break-all;margin:2px 0 12px}
.muted{color:var(--muted);font-size:16px}
.go{display:block;width:100%;margin:20px 0 0;background:var(--red);border:0;color:var(--ink);border-radius:12px;padding:15px 20px;font:600 21px var(--body);cursor:pointer;letter-spacing:.02em}
.go:hover{background:#c40000}
.go:disabled{opacity:.6;cursor:default}
#work[hidden],#calm[hidden],#err[hidden]{display:none}
.bar{height:10px;border-radius:99px;background:#333;overflow:hidden;margin:16px 0 14px}
.bar i{display:block;height:100%;width:35%;background:linear-gradient(90deg,var(--red),var(--pink));border-radius:99px;animation:slide 1.3s ease-in-out infinite}
@keyframes slide{0%{transform:translateX(-110%)}100%{transform:translateX(300%)}}
#lines{color:var(--muted);font-size:16px;min-height:4.5em}
#lines div:last-child{color:var(--ink)}
#err{color:#ff5a5a;font-weight:600}
.quit{background:none;border:0;color:var(--muted);font:inherit;text-decoration:underline;cursor:pointer;padding:0}
.quit:hover{color:var(--pink)}
</style></head><body><div class="page"><div class="box">
<div class="top"><label class="langpick"><span data-t>Language</span><select id="gslang" aria-label="Language"><option value="en">English</option><option value="es">Español</option><option value="pt">Português (Brasil)</option><option value="fr">Français</option><option value="de">Deutsch</option><option value="it">Italiano</option></select></label></div>
<img class="logo" src="{{logo}}" alt="Grim Sweeper logo">
<h1>Grim Sweeper</h1>
<div class="tag" data-t>a Downloads checker for The Sims 2</div>
<div class="card">
<div id="calm">
<h2 data-t>Don't panic</h2>
<p data-t>Grim Sweeper is going to read your Downloads folder:</p>
<span class="path">{{.Root}}</span>
<p data-t>It will only read it. Nothing gets moved, changed or deleted. Afterwards, in the report, you decide what to do with each file, and nothing happens until you press a button.</p>
<p class="muted" data-t>With lots of files this can take a few minutes. Keep Grim Sweeper's black window open while you use it.</p>
<button class="go" id="start" type="button" data-t>Start reading my files</button>
</div>
<div id="work" hidden>
<h2 data-t>Reading your files...</h2>
<div class="bar"><i></i></div>
<div id="lines"></div>
<p class="muted" data-t>Your report opens by itself when it is done.</p>
</div>
<p id="err" hidden></p>
</div>
<p class="muted" style="margin-top:16px">Grim Sweeper {{.Version}} · <button type="button" id="quit" class="quit">Close Grim Sweeper</button></p>
</div></div>
<script>
(function(){
var TOKEN={{.Token}},STATE={{.State}},saved={{.Lang}};
var L=['en','es','pt','fr','de','it'],lang='';try{lang=localStorage.getItem('gs-lang')||''}catch(e){}
if(L.indexOf(lang)<0)lang=saved;
if(L.indexOf(lang)<0){var nl=((navigator.language||'')+'').toLowerCase().slice(0,2);lang=L.indexOf(nl)>=0?nl:'en'}
var W={
es:["Idioma","un revisor de la carpeta Downloads de Los Sims 2","Que no cunda el pánico","Grim Sweeper va a leer tu carpeta Downloads:","Solo la va a leer. Nada se mueve, se cambia ni se borra. Después, en el reporte, tú decides qué hacer con cada archivo, y nada pasa hasta que presiones un botón.","Con muchos archivos puede tardar unos minutos. Deja abierta la ventana negra de Grim Sweeper mientras lo usas.","Empezar a leer mis archivos","Leyendo tus archivos...","Tu reporte se abre solo cuando termine.","Grim Sweeper está cerrado. Vuelve a abrirlo.","Algo salió mal: "],
pt:["Idioma","um verificador da pasta Downloads do The Sims 2","Não entre em pânico","O Grim Sweeper vai ler sua pasta Downloads:","Ele só vai ler. Nada é movido, alterado ou apagado. Depois, no relatório, você decide o que fazer com cada arquivo, e nada acontece até você clicar num botão.","Com muitos arquivos pode levar alguns minutos. Deixe a janela preta do Grim Sweeper aberta enquanto usa.","Começar a ler meus arquivos","Lendo seus arquivos...","Seu relatório abre sozinho quando terminar.","O Grim Sweeper está fechado. Abra de novo.","Algo deu errado: "],
fr:["Langue","un vérificateur du dossier Downloads des Sims 2","Pas de panique","Grim Sweeper va lire votre dossier Downloads :","Il va seulement le lire. Rien n'est déplacé, modifié ni supprimé. Ensuite, dans le rapport, vous décidez quoi faire de chaque fichier, et rien ne se passe tant que vous n'appuyez pas sur un bouton.","Avec beaucoup de fichiers, cela peut prendre quelques minutes. Gardez la fenêtre noire de Grim Sweeper ouverte pendant que vous l'utilisez.","Commencer à lire mes fichiers","Lecture de vos fichiers...","Votre rapport s'ouvre tout seul une fois terminé.","Grim Sweeper est fermé. Relancez-le.","Une erreur s'est produite : "],
de:["Sprache","ein Prüfer für den Downloads-Ordner von Die Sims 2","Keine Panik","Grim Sweeper liest jetzt deinen Downloads-Ordner:","Es wird nur gelesen. Nichts wird verschoben, geändert oder gelöscht. Danach entscheidest du im Bericht, was mit jeder Datei passiert, und nichts geschieht, bevor du einen Knopf drückst.","Bei vielen Dateien kann das ein paar Minuten dauern. Lass das schwarze Fenster von Grim Sweeper offen, solange du es nutzt.","Meine Dateien lesen","Lese deine Dateien...","Dein Bericht öffnet sich von selbst, wenn es fertig ist.","Grim Sweeper ist geschlossen. Starte es erneut.","Etwas ist schiefgelaufen: "],
it:["Lingua","un controllore della cartella Downloads di The Sims 2","Niente panico","Grim Sweeper sta per leggere la tua cartella Downloads:","La leggerà soltanto. Niente viene spostato, modificato o cancellato. Poi, nel rapporto, decidi tu cosa fare con ogni file, e non succede niente finché non premi un pulsante.","Con molti file può volerci qualche minuto. Tieni aperta la finestra nera di Grim Sweeper mentre lo usi.","Inizia a leggere i miei file","Lettura dei tuoi file...","Il tuo rapporto si apre da solo quando ha finito.","Grim Sweeper è chiuso. Riaprilo.","Qualcosa è andato storto: "]};
var Q={en:["Close Grim Sweeper","Grim Sweeper is closed. You can close this tab now."],es:["Cerrar Grim Sweeper","Grim Sweeper está cerrado. Ya puedes cerrar esta pestaña."],pt:["Fechar o Grim Sweeper","O Grim Sweeper está fechado. Já pode fechar esta aba."],fr:["Fermer Grim Sweeper","Grim Sweeper est fermé. Vous pouvez fermer cet onglet."],de:["Grim Sweeper beenden","Grim Sweeper ist beendet. Du kannst diesen Tab jetzt schließen."],it:["Chiudi Grim Sweeper","Grim Sweeper è chiuso. Ora puoi chiudere questa scheda."]};
var EN2=["Grim Sweeper is closed. Run it again.","Something went wrong: "];
function msg(i){return W[lang]?W[lang][9+i]:EN2[i]}
var sel=document.getElementById('gslang');
function api(path,body){return fetch(path,{method:body?'POST':'GET',headers:{'X-Token':TOKEN,'Content-Type':'application/json'},body:body?JSON.stringify(body):undefined})
.then(function(r){return r.json()}).catch(function(){return{ok:false,error:msg(0)}})}
function apply(){document.documentElement.lang=lang;sel.value=lang;document.getElementById('quit').textContent=(Q[lang]||Q.en)[0];
[].forEach.call(document.querySelectorAll('[data-t]'),function(el,i){if(el.dataset.en==null)el.dataset.en=el.textContent;el.textContent=W[lang]?W[lang][i]:el.dataset.en})}
apply();
sel.addEventListener('change',function(){lang=sel.value;try{localStorage.setItem('gs-lang',lang)}catch(e){}apply();api('/api/lang',{lang:lang})});
var err=document.getElementById('err'),lines=document.getElementById('lines');
function showWork(){document.getElementById('calm').hidden=true;document.getElementById('work').hidden=false}
function poll(){api('/api/progress').then(function(r){
if(!r.ok){fail(r.error);return}
lines.innerHTML='';(r.lines||[]).slice(-4).forEach(function(t){var d=document.createElement('div');d.textContent=t;lines.appendChild(d)});
if(r.state==='done'){location.reload();return}
if(r.state==='error'){fail(r.error);return}
setTimeout(poll,400)})}
function fail(m){err.hidden=false;err.textContent=msg(1)+(m||'');
var b=document.getElementById('start');document.getElementById('calm').hidden=false;document.getElementById('work').hidden=true;b.disabled=false}
document.getElementById('start').addEventListener('click',function(){var b=this;b.disabled=true;err.hidden=true;
try{localStorage.setItem('gs-lang',lang)}catch(e){}
api('/api/start',{lang:lang}).then(function(r){if(!r.ok){fail(r.error);return}showWork();poll()})});
if(STATE==='scanning'){showWork();poll()}
document.getElementById('quit').addEventListener('click',function(){api('/api/quit',{}).then(function(){document.querySelector('.box').innerHTML='<h2 style="margin-top:30vh">'+(Q[lang]||Q.en)[1]+'</h2>'})});
})();
</script></body></html>`
~~~~

## dialog.go

SHA-256: `bb651c4e9580b7b941cead1b52e4ac0ec7c0d83c8bea0cf72ffde1a62f8d61cf`

~~~~go
package main

import (
	"context"
	"errors"
	"os"
	"os/exec"
	"runtime"
	"strings"
	"time"
)

var errNoDialog = errors.New("no folder window available on this computer")

const pickPrompt = "Choose where Grim Sweeper keeps the mods you take out for testing"

// Windows: the standard folder window, opened through PowerShell so the
// program needs nothing extra. The start folder travels in an environment
// variable, never inside the script text.
const winPickScript = `$ErrorActionPreference='Stop'; Add-Type -AssemblyName System.Windows.Forms; [Console]::OutputEncoding=[System.Text.Encoding]::UTF8; $d=New-Object System.Windows.Forms.FolderBrowserDialog; $d.Description=$env:GS_PROMPT; $d.ShowNewFolderButton=$true; if($env:GS_START -and (Test-Path -LiteralPath $env:GS_START)){$d.SelectedPath=$env:GS_START}; $o=New-Object System.Windows.Forms.Form; $o.TopMost=$true; $o.ShowInTaskbar=$false; $o.Opacity=0; $o.StartPosition='CenterScreen'; $o.Show(); $o.Activate(); $r=$d.ShowDialog($o); $o.Close(); if($r -eq [System.Windows.Forms.DialogResult]::OK){Write-Output $d.SelectedPath}`

// pickFolder opens the system's own "choose a folder" window.
// It returns "" when the person cancels.
func pickFolder(start string) (string, error) {
	ctx, cancel := context.WithTimeout(context.Background(), 15*time.Minute)
	defer cancel()
	var cmd *exec.Cmd
	switch runtime.GOOS {
	case "windows":
		cmd = exec.CommandContext(ctx, "powershell", "-NoProfile", "-NonInteractive", "-STA", "-Command", winPickScript)
	case "darwin":
		cmd = exec.CommandContext(ctx, "osascript", "-e", `POSIX path of (choose folder with prompt "`+pickPrompt+`")`)
	default:
		z, err := exec.LookPath("zenity")
		if err != nil {
			return "", errNoDialog
		}
		cmd = exec.CommandContext(ctx, z, "--file-selection", "--directory", "--title="+pickPrompt)
	}
	cmd.Env = append(os.Environ(), "GS_START="+start, "GS_PROMPT="+pickPrompt)
	out, err := cmd.Output()
	path := strings.TrimSpace(strings.TrimPrefix(string(out), "\xef\xbb\xbf"))
	if err != nil {
		var ee *exec.ExitError
		if errors.As(err, &ee) && path == "" && runtime.GOOS != "windows" {
			return "", nil // cancel is reported as a failed exit on Mac and Linux
		}
		if path == "" {
			return "", errNoDialog
		}
	}
	return path, nil
}
~~~~

## unzip.go

SHA-256: `15be9899782d2c94059b4f9157c2c9135d0881ee6bb56f58d9d611839d3c4822`

~~~~go
package main

// Unpacking for the "Not installed yet" section. An archive is unpacked into
// the folder it sits in, without ever overwriting a file that is already
// there, and then the archive itself is moved to the Grimsweeper_rars folder
// next to Downloads, into a subfolder with the same path it had in Downloads.
// .zip is handled here; .rar and .7z use 7-Zip, WinRAR or the system tar.

import (
	"archive/zip"
	"context"
	"crypto/rand"
	"encoding/hex"
	"errors"
	"fmt"
	"io"
	"io/fs"
	"os"
	"os/exec"
	"path/filepath"
	"runtime"
	"sort"
	"strings"
	"time"
)

const rarsFolderName = "Grimsweeper_rars"

func defaultRarsRoot(root string) string { return filepath.Join(filepath.Dir(root), rarsFolderName) }

var archiveExts = map[string]bool{".zip": true, ".rar": true, ".7z": true}

// safeArchiveRel turns a path from the report into a clean relative path to an
// archive inside Downloads, or fails.
func safeArchiveRel(p string) (string, error) {
	if p == "" || strings.ContainsRune(p, 0) {
		return "", errors.New("empty path")
	}
	c := filepath.Clean(filepath.FromSlash(p))
	if filepath.IsAbs(c) || filepath.VolumeName(c) != "" || strings.HasPrefix(c, string(filepath.Separator)) {
		return "", errors.New("not a relative path")
	}
	for _, part := range strings.Split(c, string(filepath.Separator)) {
		if part == ".." || part == "." || part == "" {
			return "", errors.New("not a path inside the folder")
		}
	}
	if !archiveExts[strings.ToLower(filepath.Ext(c))] {
		return "", errors.New("only .zip, .rar and .7z files can be unpacked here")
	}
	return c, nil
}

type unzipResult struct {
	Added     int      `json:"added"`
	Skipped   int      `json:"skipped"`
	SkipNames []string `json:"skipNames,omitempty"`
	MovedTo   string   `json:"movedTo"`
	Tool      string   `json:"tool"`
}

// unpackArchive does the whole job for one archive.
func unpackArchive(root, rarsRoot, rel string) (*unzipResult, error) {
	src := filepath.Join(root, rel)
	st, err := os.Lstat(src)
	if err != nil {
		return nil, errors.New("the archive is no longer there")
	}
	if !st.Mode().IsRegular() {
		return nil, errors.New("that is not a normal file")
	}
	if err := os.MkdirAll(rarsRoot, 0o755); err != nil {
		return nil, err
	}
	// unpack into a private staging folder first, on the same drive as the
	// archive folder when possible, so nothing in Downloads is touched yet
	staging := filepath.Join(rarsRoot, ".unpacking-"+randHex())
	if err := os.MkdirAll(staging, 0o755); err != nil {
		return nil, err
	}
	defer os.RemoveAll(staging) // only ever holds fresh copies made here

	res := &unzipResult{}
	if strings.EqualFold(filepath.Ext(src), ".zip") {
		res.Tool = "built in"
		if err := extractZip(src, staging); err != nil {
			return nil, fmt.Errorf("could not unpack this zip (%v). It may be damaged, download it again", err)
		}
	} else {
		tool, err := extractWithTool(src, staging)
		if err != nil {
			return nil, err
		}
		res.Tool = tool
	}

	// move every unpacked file into the archive's folder, never overwriting
	destDir := filepath.Dir(src)
	var files []string
	filepath.WalkDir(staging, func(p string, d fs.DirEntry, err error) error {
		if err != nil {
			return nil
		}
		name := d.Name()
		if d.IsDir() {
			if name == "__MACOSX" {
				return filepath.SkipDir
			}
			return nil
		}
		if !d.Type().IsRegular() || name == ".DS_Store" || strings.HasPrefix(name, "._") {
			return nil
		}
		files = append(files, p)
		return nil
	})
	if len(files) == 0 {
		return nil, errors.New("the archive is empty, so nothing was unpacked and it stays where it is")
	}
	sort.Strings(files)
	for _, p := range files {
		r, err := filepath.Rel(staging, p)
		if err != nil || strings.HasPrefix(r, "..") {
			continue
		}
		dst := filepath.Join(destDir, r)
		if !inside(root, dst) {
			continue // never write outside Downloads
		}
		if exists(dst) {
			res.Skipped++
			if len(res.SkipNames) < 5 {
				res.SkipNames = append(res.SkipNames, filepath.ToSlash(r))
			}
			continue
		}
		if err := os.MkdirAll(filepath.Dir(dst), 0o755); err != nil {
			return res, err
		}
		if err := os.Rename(p, dst); err != nil {
			fi, _ := os.Stat(p)
			mode := fs.FileMode(0o644)
			if fi != nil {
				mode = fi.Mode()
			}
			if err2 := copyThenRemove(p, dst, mode); err2 != nil {
				return res, fmt.Errorf("could not place %s (%v)", filepath.ToSlash(r), err2)
			}
		}
		res.Added++
	}

	// put the archive away, keeping its folder path, never overwriting
	// a loose archive in Downloads goes into a "Downloads" subfolder, so every
	// archive sits in a folder named like the one it came from
	keep := rel
	if filepath.Dir(rel) == "." {
		keep = filepath.Join(filepath.Base(root), rel)
	}
	target := uniquePath(filepath.Join(rarsRoot, keep))
	if err := os.MkdirAll(filepath.Dir(target), 0o755); err != nil {
		return res, err
	}
	if err := os.Rename(src, target); err != nil {
		if err2 := copyThenRemove(src, target, st.Mode()); err2 != nil {
			return res, fmt.Errorf("unpacked, but could not move the archive (%v). Is it open in another program?", err2)
		}
	}
	if r, err := filepath.Rel(filepath.Dir(rarsRoot), target); err == nil {
		res.MovedTo = filepath.ToSlash(r)
	} else {
		res.MovedTo = target
	}
	return res, nil
}

// uniquePath adds " (2)", " (3)" ... before the extension when p is taken.
func uniquePath(p string) string {
	if !exists(p) {
		return p
	}
	ext := filepath.Ext(p)
	base := strings.TrimSuffix(p, ext)
	for i := 2; ; i++ {
		c := fmt.Sprintf("%s (%d)%s", base, i, ext)
		if !exists(c) {
			return c
		}
	}
}

func randHex() string {
	b := make([]byte, 6)
	rand.Read(b)
	return hex.EncodeToString(b)
}

// extractZip unpacks a zip into dest, refusing entries that would land
// outside it.
func extractZip(src, dest string) error {
	zr, err := zip.OpenReader(src)
	if err != nil {
		return err
	}
	defer zr.Close()
	const maxTotal = 8 << 30 // refuse absurd archives
	var total uint64
	for _, f := range zr.File {
		name := filepath.FromSlash(strings.ReplaceAll(f.Name, "\\", "/"))
		p := filepath.Join(dest, name)
		if !inside(dest, p) || p == dest {
			continue
		}
		if f.FileInfo().IsDir() {
			os.MkdirAll(p, 0o755)
			continue
		}
		if !f.Mode().IsRegular() && f.Mode()&fs.ModeType != 0 {
			continue // links and other special entries
		}
		total += f.UncompressedSize64
		if total > maxTotal {
			return errors.New("the archive is too large")
		}
		if err := os.MkdirAll(filepath.Dir(p), 0o755); err != nil {
			return err
		}
		rc, err := f.Open()
		if err != nil {
			return err
		}
		out, err := os.OpenFile(p, os.O_WRONLY|os.O_CREATE|os.O_EXCL, 0o644)
		if err != nil {
			rc.Close()
			if os.IsExist(err) {
				continue // the same name twice inside one zip: keep the first
			}
			return err
		}
		_, err = io.Copy(out, io.LimitReader(rc, int64(f.UncompressedSize64)+1))
		rc.Close()
		if cerr := out.Close(); err == nil {
			err = cerr
		}
		if err != nil {
			return err
		}
	}
	return nil
}

type unpacker struct {
	name string
	path string
	args func(src, dest string) []string
	exts map[string]bool
}

func findUnpackers() []unpacker {
	var out []unpacker
	add := func(name string, cands []string, exts []string, args func(src, dest string) []string) {
		for _, c := range cands {
			p := c
			if !strings.ContainsAny(c, `/\`) {
				lp, err := exec.LookPath(c)
				if err != nil {
					continue
				}
				p = lp
			} else if !exists(c) {
				continue
			}
			m := map[string]bool{}
			for _, e := range exts {
				m[e] = true
			}
			out = append(out, unpacker{name, p, args, m})
			return
		}
	}
	sevenArgs := func(src, dest string) []string { return []string{"x", "-y", "-o" + dest, "--", src} }
	rarArgs := func(src, dest string) []string {
		return []string{"x", "-y", "-ibck", src, dest + string(filepath.Separator)}
	}
	unrarArgs := func(src, dest string) []string { return []string{"x", "-y", src, dest + string(filepath.Separator)} }
	tarArgs := func(src, dest string) []string { return []string{"-xf", src, "-C", dest} }
	switch runtime.GOOS {
	case "windows":
		pf := []string{os.Getenv("ProgramFiles"), os.Getenv("ProgramW6432"), os.Getenv("ProgramFiles(x86)")}
		var seven, winrar, unrar []string
		for _, d := range pf {
			if d == "" {
				continue
			}
			seven = append(seven, filepath.Join(d, "7-Zip", "7z.exe"))
			winrar = append(winrar, filepath.Join(d, "WinRAR", "WinRAR.exe"))
			unrar = append(unrar, filepath.Join(d, "WinRAR", "UnRAR.exe"))
		}
		add("7-Zip", append([]string{"7z", "7za", "7zz"}, seven...), []string{".rar", ".7z"}, sevenArgs)
		add("WinRAR", winrar, []string{".rar", ".7z"}, rarArgs)
		add("UnRAR", unrar, []string{".rar"}, unrarArgs)
		sys := filepath.Join(os.Getenv("SystemRoot"), "System32", "tar.exe")
		add("Windows tar", []string{sys, "tar"}, []string{".rar", ".7z"}, tarArgs)
	case "darwin":
		add("7-Zip", []string{"7zz", "7z", "/opt/homebrew/bin/7zz", "/opt/homebrew/bin/7z", "/usr/local/bin/7z"}, []string{".rar", ".7z"}, sevenArgs)
		add("unrar", []string{"unrar", "/opt/homebrew/bin/unrar", "/usr/local/bin/unrar"}, []string{".rar"}, unrarArgs)
		add("tar", []string{"/usr/bin/tar", "bsdtar"}, []string{".rar", ".7z"}, tarArgs)
	default:
		add("7-Zip", []string{"7zz", "7z", "7za"}, []string{".rar", ".7z"}, sevenArgs)
		add("unrar", []string{"unrar"}, []string{".rar"}, unrarArgs)
		add("bsdtar", []string{"bsdtar"}, []string{".rar", ".7z"}, tarArgs)
	}
	return out
}

// extractWithTool tries each available program until one works.
func extractWithTool(src, dest string) (string, error) {
	ext := strings.ToLower(filepath.Ext(src))
	var tried []string
	for _, u := range findUnpackers() {
		if !u.exts[ext] {
			continue
		}
		// a fresh folder for each try, so a half run never mixes in
		os.RemoveAll(dest)
		os.MkdirAll(dest, 0o755)
		ctx, cancel := context.WithTimeout(context.Background(), 10*time.Minute)
		cmd := exec.CommandContext(ctx, u.path, u.args(src, dest)...)
		cmd.Stdin = nil
		out, err := cmd.CombinedOutput()
		cancel()
		if err == nil {
			return u.name, nil
		}
		msg := strings.TrimSpace(string(out))
		if len(msg) > 160 {
			msg = msg[len(msg)-160:]
		}
		tried = append(tried, u.name+": "+firstLine(msg, err))
	}
	if len(tried) == 0 {
		return "", errors.New("to unpack " + ext + " files I need 7-Zip (free at 7-zip.org) or WinRAR. Zip files always work")
	}
	return "", errors.New("could not unpack it (" + strings.Join(tried, "; ") + "). The file may be damaged or need a password")
}

func firstLine(s string, err error) string {
	for _, l := range strings.Split(s, "\n") {
		l = strings.TrimSpace(l)
		if l != "" && (strings.Contains(strings.ToLower(l), "error") || strings.Contains(strings.ToLower(l), "can")) {
			return l
		}
	}
	return err.Error()
}
~~~~

## s2pack.go

SHA-256: `08b8f6bf446f499f431ed63a26f367610b9d12855b6938214274ce057d1b82c8`

~~~~go
package main

// Installing .Sims2Pack files from the "Not installed yet" section.
//
// Grim Sweeper does not unpack these itself. It opens each one in the
// Sims2Pack Clean Installer, which knows how to place lots and Sims as well
// as ordinary content, and waits for that window to close. It then looks at
// what appeared, moves the new package files next to where the pack was (the
// same idea as "Unzip here"), and puts the pack away in GrimSweeper_Sims2Packs
// next to Downloads, in a folder named like the one it came from.

import (
	"context"
	"errors"
	"fmt"
	"os"
	"os/exec"
	"path/filepath"
	"runtime"
	"sort"
	"strings"
	"syscall"
	"time"
)

const packsFolderName = "GrimSweeper_Sims2Packs"
const oldPacksFolderName = "Grimsweeper_sims2packs" // spelling used in 0.20 and 0.21

func defaultPacksRoot(root string) string { return filepath.Join(filepath.Dir(root), packsFolderName) }

// adoptOldPacksFolder gives a folder made by 0.20 or 0.21 the new spelling.
// On Windows the two names are the same folder, so it goes through a
// temporary name. Nothing inside is touched.
func adoptOldPacksFolder(root string) {
	parent := filepath.Dir(root)
	ents, err := os.ReadDir(parent)
	if err != nil {
		return
	}
	hasOld, hasNew := false, false
	for _, e := range ents {
		if e.IsDir() && e.Name() == oldPacksFolderName {
			hasOld = true
		}
		if e.Name() == packsFolderName {
			hasNew = true
		}
	}
	if !hasOld || hasNew {
		return
	}
	old, tmp := filepath.Join(parent, oldPacksFolderName), filepath.Join(parent, packsFolderName+".renaming")
	if exists(tmp) || os.Rename(old, tmp) != nil {
		return
	}
	if os.Rename(tmp, filepath.Join(parent, packsFolderName)) != nil {
		os.Rename(tmp, old) // put it back as it was
		return
	}
	fmt.Printf(T("Renamed your %q folder to %q.\n"), oldPacksFolderName, packsFolderName)
}

// safePackRel turns a path from the report into a clean relative path to a
// .Sims2Pack file inside Downloads, or fails.
func safePackRel(p string) (string, error) {
	if p == "" || strings.ContainsRune(p, 0) {
		return "", errors.New("empty path")
	}
	c := filepath.Clean(filepath.FromSlash(p))
	if filepath.IsAbs(c) || filepath.VolumeName(c) != "" || strings.HasPrefix(c, string(filepath.Separator)) {
		return "", errors.New("not a relative path")
	}
	for _, part := range strings.Split(c, string(filepath.Separator)) {
		if part == ".." || part == "." || part == "" {
			return "", errors.New("not a path inside the folder")
		}
	}
	if !strings.EqualFold(filepath.Ext(c), ".sims2pack") {
		return "", errors.New("only .Sims2Pack files can be installed here")
	}
	return c, nil
}

// exeInDir picks the Clean Installer program inside a folder.
func exeInDir(dir string) string {
	ents, err := os.ReadDir(dir)
	if err != nil {
		return ""
	}
	best := ""
	for _, e := range ents {
		n := strings.ToLower(e.Name())
		if e.IsDir() || !strings.HasSuffix(n, ".exe") || strings.HasPrefix(n, "unins") {
			continue
		}
		if strings.Contains(n, "sims2pack") {
			return filepath.Join(dir, e.Name())
		}
		if best == "" && (strings.Contains(n, "clean") || strings.Contains(n, "s2pci")) {
			best = filepath.Join(dir, e.Name())
		}
	}
	return best
}

// findCleanInstaller returns the program to run. saved is the folder or file
// the person chose, if any.
func findCleanInstaller(saved string) (string, error) {
	if saved != "" {
		if st, err := os.Stat(saved); err == nil {
			if !st.IsDir() {
				return saved, nil
			}
			if exe := exeInDir(saved); exe != "" {
				return exe, nil
			}
			return "", errors.New("I could not find the Clean Installer program inside " + saved)
		}
		return "", errors.New("the Clean Installer folder no longer exists: " + saved)
	}
	if runtime.GOOS != "windows" {
		return "", errors.New("the Sims2Pack Clean Installer only runs on Windows")
	}
	names := []string{"Sims 2 Clean Installer", "Sims2Pack Clean Installer", "Sims2 Clean Installer", "Sims 2 Pack Clean Installer"}
	var dirs []string
	for _, pf := range []string{os.Getenv("ProgramFiles(x86)"), os.Getenv("ProgramFiles"), os.Getenv("ProgramW6432")} {
		if pf != "" {
			for _, n := range names {
				dirs = append(dirs, filepath.Join(pf, n))
			}
		}
	}
	for d := 'C'; d <= 'Z'; d++ {
		drive := string(d) + `:\`
		if _, err := os.Stat(drive); err != nil {
			continue
		}
		for _, n := range names {
			dirs = append(dirs, filepath.Join(drive, n), filepath.Join(drive, "Program Files (x86)", n), filepath.Join(drive, "Program Files", n))
		}
	}
	for _, d := range dirs {
		if exe := exeInDir(d); exe != "" {
			return exe, nil
		}
	}
	return "", errors.New("I could not find the Sims2Pack Clean Installer. Set its folder under \"Not installed yet\"")
}

// Windows error 740: the program is set to run as administrator.
const errElevationRequired = syscall.Errno(740)

// The same start, but through the Windows permission prompt (UAC). The paths
// travel in environment variables, never inside the script text.
const elevatedStartScript = `$ErrorActionPreference='Stop'; Start-Process -FilePath $env:GS_EXE -ArgumentList ('"{0}"' -f $env:GS_FILE) -WorkingDirectory $env:GS_DIR -Verb RunAs -Wait`

// runCleanInstaller opens the pack in the Clean Installer and waits until its
// window is closed. Its exit code says nothing useful, the folders do.
func runCleanInstaller(ctx context.Context, exe, src string) error {
	cmd := exec.CommandContext(ctx, exe, src)
	cmd.Dir = filepath.Dir(exe)
	err := cmd.Start()
	if err == nil {
		cmd.Wait()
		return nil
	}
	var en syscall.Errno
	if runtime.GOOS == "windows" && errors.As(err, &en) && en == errElevationRequired {
		ps := exec.CommandContext(ctx, "powershell", "-NoProfile", "-NonInteractive", "-Command", elevatedStartScript)
		ps.Env = append(os.Environ(), "GS_EXE="+exe, "GS_FILE="+src, "GS_DIR="+filepath.Dir(exe))
		if out, e2 := ps.CombinedOutput(); e2 != nil && ctx.Err() == nil {
			msg := strings.ToLower(string(out))
			if strings.Contains(msg, "cancel") || strings.Contains(msg, "1223") {
				return errors.New("Windows asked for permission to open the Clean Installer and the answer was No, so nothing was installed")
			}
			return errors.New("the Clean Installer needs administrator permission and I could not open it that way. Try running Grim Sweeper itself as administrator (right click, Run as administrator)")
		}
		return nil
	}
	return fmt.Errorf("could not start the Clean Installer (%v)", err)
}

type fileSig struct {
	size int64
	mod  int64
}

// snapshot lists the files sitting directly in a folder.
func snapshot(dir string) map[string]fileSig {
	out := map[string]fileSig{}
	ents, err := os.ReadDir(dir)
	if err != nil {
		return out
	}
	for _, e := range ents {
		if e.IsDir() {
			continue
		}
		if inf, err := e.Info(); err == nil && inf.Mode().IsRegular() {
			out[e.Name()] = fileSig{inf.Size(), inf.ModTime().UnixNano()}
		}
	}
	return out
}

// newIn returns the names that are new, and those that changed, since before.
func newIn(before, after map[string]fileSig) (added, changed []string) {
	for n, s := range after {
		if old, ok := before[n]; !ok {
			added = append(added, n)
		} else if old != s {
			changed = append(changed, n)
		}
	}
	sort.Strings(added)
	sort.Strings(changed)
	return
}

type packResult struct {
	Installed int      `json:"installed"`         // new or changed files seen anywhere
	Placed    int      `json:"placed"`            // new packages moved next to where the pack was
	PlacedIn  string   `json:"placedIn"`          // that folder, relative to Downloads
	Stayed    int      `json:"stayed"`            // new packages left loose in Downloads
	Elsewhere []string `json:"elsewhere"`         // "2 in Teleport", "1 in SavedSims"
	MovedTo   string   `json:"movedTo,omitempty"` // where the pack went
	Quick     bool     `json:"quick"`             // the installer closed almost at once
}

// putPackAway moves a .Sims2Pack out of Downloads, keeping its folder path.
func putPackAway(root, packsRoot, rel string) (string, error) {
	src := filepath.Join(root, rel)
	st, err := os.Lstat(src)
	if err != nil {
		return "", errors.New("the pack is no longer there")
	}
	if !st.Mode().IsRegular() {
		return "", errors.New("that is not a normal file")
	}
	keep := rel
	if filepath.Dir(rel) == "." {
		keep = filepath.Join(filepath.Base(root), rel)
	}
	target := uniquePath(filepath.Join(packsRoot, keep))
	if err := os.MkdirAll(filepath.Dir(target), 0o755); err != nil {
		return "", err
	}
	if err := os.Rename(src, target); err != nil {
		if err2 := copyThenRemove(src, target, st.Mode()); err2 != nil {
			return "", fmt.Errorf("could not move the pack (%v). Is it still open in the Clean Installer?", err2)
		}
	}
	if r, err := filepath.Rel(filepath.Dir(packsRoot), target); err == nil {
		return filepath.ToSlash(r), nil
	}
	return target, nil
}

// installPack opens one pack in the Clean Installer, waits for it to close and
// tidies up afterwards.
func installPack(root, packsRoot, exe, rel string) (*packResult, error) {
	src := filepath.Join(root, rel)
	if st, err := os.Lstat(src); err != nil || !st.Mode().IsRegular() {
		return nil, errors.New("the pack is no longer there")
	}
	docs := filepath.Dir(root) // the game's own documents folder
	watch := map[string]string{"Teleport": filepath.Join(docs, "Teleport"), "LotCatalog": filepath.Join(docs, "LotCatalog"), "SavedSims": filepath.Join(docs, "SavedSims")}
	beforeDl := snapshot(root)
	before := map[string]map[string]fileSig{}
	for k, d := range watch {
		before[k] = snapshot(d)
	}

	ctx, cancel := context.WithTimeout(context.Background(), 30*time.Minute)
	defer cancel()
	started := time.Now()
	if err := runCleanInstaller(ctx, exe, src); err != nil {
		return nil, err
	}
	res := &packResult{Quick: time.Since(started) < 3*time.Second}
	if ctx.Err() != nil {
		return nil, errors.New("the Clean Installer stayed open for more than 30 minutes, so I stopped waiting. Nothing was moved")
	}

	added, changed := newIn(beforeDl, snapshot(root))
	res.Installed = len(added) + len(changed)
	for _, k := range []string{"Teleport", "LotCatalog", "SavedSims"} {
		a, c := newIn(before[k], snapshot(watch[k]))
		if n := len(a) + len(c); n > 0 {
			res.Installed += n
			res.Elsewhere = append(res.Elsewhere, fmt.Sprintf("%d in %s", n, k))
		}
	}
	if res.Installed == 0 {
		return res, nil // nothing appeared: leave the pack where it is
	}

	// move the brand new packages next to where the pack was, never overwriting
	destDir := filepath.Dir(src)
	for _, n := range added {
		if !strings.EqualFold(filepath.Ext(n), ".package") {
			continue
		}
		if destDir == root {
			res.Stayed++
			continue
		}
		from, to := filepath.Join(root, n), filepath.Join(destDir, n)
		if exists(to) {
			res.Stayed++
			continue
		}
		if err := os.Rename(from, to); err != nil {
			res.Stayed++
			continue
		}
		res.Placed++
	}
	if d := filepath.Dir(rel); d != "." {
		res.PlacedIn = filepath.ToSlash(d)
	}
	moved, err := putPackAway(root, packsRoot, rel)
	if err != nil {
		return res, err
	}
	res.MovedTo = moved
	return res, nil
}
~~~~

## assets.go

SHA-256: `614732c06b34fc5cb95efe0429f2c5a686280e802b1c32b121804223fcbf5c22`

~~~~go
package main

// The report's look: the Grim Sweeper logo and the two OPTI fonts, built into
// the program so the report works offline and as a single file.

import (
	"embed"
	"encoding/base64"
	"html/template"
)

//go:embed assets/civet.otf assets/engravers.otf assets/logo.png assets/icon.png
var assetFS embed.FS

func dataURL(name, mime string) string {
	b, err := assetFS.ReadFile("assets/" + name)
	if err != nil {
		return ""
	}
	return "data:" + mime + ";base64," + base64.StdEncoding.EncodeToString(b)
}

var (
	fontFaces = template.CSS(`@font-face{font-family:"GS Civet";src:url(` + dataURL("civet.otf", "font/otf") + `) format("opentype");font-weight:400 700;font-display:block;size-adjust:120%;unicode-range:U+0000-00A0,U+00A2-00BE,U+00C0-10FFFF}
@font-face{font-family:"GS Engravers";src:url(` + dataURL("engravers.otf", "font/otf") + `) format("opentype");font-weight:400 700;font-display:block}
`)
	logoURL = template.URL(dataURL("logo.png", "image/png"))
	iconURL = template.URL(dataURL("icon.png", "image/png"))
)
~~~~

## i18n.go

SHA-256: `6a6b5cb269141e8af4e217d001c889424f37ba1fe5fbf4d0332fddd5cb1a83c4`

~~~~go
package main

// Language picker for the report (English and Spanish). The report is
// written in English; in Spanish a small script swaps every text it shows,
// including buttons and messages added later, using the table below.

const i18nTmpl = `{{define "i18nhead"}}<script>
var GS_LANG=(function(){var L=['en','es','pt','fr','de','it'],v='';try{v=localStorage.getItem('gs-lang')||''}catch(e){}
if(L.indexOf(v)<0)v={{.Lang}};
if(L.indexOf(v)<0){var n=((navigator.language||'')+'').toLowerCase().slice(0,2);v=L.indexOf(n)>=0?n:'en'}
document.documentElement.lang=v;if(v!=='en')document.documentElement.classList.add('gs-wait');
setTimeout(function(){document.documentElement.classList.remove('gs-wait')},2500);return v})();
</script>{{end}}

{{define "i18ncss"}}
.gs-wait body{visibility:hidden}
.langpick{margin-left:auto;align-self:flex-start;display:flex;align-items:center;gap:8px;color:var(--muted);font-size:14px}
.langpick select{background:var(--card);color:var(--ink);border:1px solid var(--line);border-radius:8px;padding:5px 10px;font:inherit;font-size:15px;cursor:pointer}
.langpick select:hover{border-color:var(--pink)}
{{end}}

{{define "i18nhtml"}}<label class="langpick"><span>Language</span><select id="gslang" aria-label="Language"><option value="en">English</option><option value="es">Español</option><option value="pt">Português (Brasil)</option><option value="fr">Français</option><option value="de">Deutsch</option><option value="it">Italiano</option></select></label>{{end}}

{{define "i18njs"}}<script>
(function(){
var LANGS=['en','es','pt','fr','de','it'];
var lang=window.GS_LANG||'en',sel=document.getElementById('gslang');
function persist(v){try{localStorage.setItem('gs-lang',v)}catch(e){}
if(window.LIVE&&window.TOKEN){return fetch('/api/lang',{method:'POST',headers:{'X-Token':TOKEN,'Content-Type':'application/json'},body:JSON.stringify({lang:v})}).catch(function(){})}
return Promise.resolve()}
if(sel){sel.value=lang;sel.addEventListener('change',function(){var v=sel.value;persist(v).then(function(){location.reload()})})}
window.GS_TR={tr:function(s){return s},lines:function(s){return s}};
var ALL={"es": {"a Downloads checker for The Sims 2": "un revisor de la carpeta Downloads de Los Sims 2", "Sul sul! Here is what I found in your Downloads.": "¡Sul sul! Esto es lo que encontré en tu carpeta Downloads.", "package files": "archivos package", "total size": "tamaño total", "folders": "carpetas", "resources inside them": "recursos dentro de ellos", "things worth a look": "cosas que vale la pena revisar", "Language": "Idioma", "Choose where to start:": "Elige por dónde empezar:", "Close Grim Sweeper": "Cerrar Grim Sweeper", "Grim Sweeper is closed. You can close this tab now.": "Grim Sweeper está cerrado. Ya puedes cerrar esta pestaña.", "Broken or unreadable files": "Archivos dañados o ilegibles", "Files cut short": "Archivos incompletos", "Empty packages": "Packages vacíos", "Files made for another game": "Archivos hechos para otro juego", "Not installed yet": "Aún sin instalar", "Switched off or misnamed": "Desactivados o mal nombrados", "Buried too deep or path too long": "Demasiado escondidos o con ruta muy larga", "Tidy up": "Limpieza", "Mod conflicts": "Conflictos entre mods", "Same ID, same file name": "Mismo ID, mismo nombre de archivo", "Same ID, similar file names": "Mismo ID, nombres de archivo parecidos", "Same ID, different file names": "Mismo ID, nombres de archivo distintos", "Content replaced by another file": "Contenido reemplazado por otro archivo", "Identical files": "Archivos idénticos", "Same file name, different content": "Mismo nombre, distinto contenido", "Shared pieces that are identical": "Piezas compartidas idénticas", "Files nobody is looking after: broken, unread or left behind.": "Archivos que nadie está cuidando: dañados, sin leer o abandonados.", "Mods and content that cannot behave together. She has noticed.": "Mods y contenido que no saben portarse bien juntos. Ella ya se dio cuenta.", "Time to say goodbye to the extra copies.": "Hora de decirles adiós a las copias de más.", "He takes a mod away for testing. Unlike the real one, he brings it back.": "Se lleva un mod para hacer pruebas. A diferencia del de verdad, sí lo devuelve.", "Something is on fire in your game? Describe it and take the problem to an AI chat.": "¿Algo se está quemando en tu juego? Descríbelo y lleva el problema a un chat de IA.", "Filter by file or folder name...": "Filtrar por nombre de archivo o carpeta...", "Hide reviewed": "Ocultar revisados", "Clear all checks": "Quitar todas las marcas", "Collapse all": "Contraer todo", "Expand all": "Expandir todo", "Your browser is not saving checks for this file, they will reset when you close it.": "Tu navegador no está guardando las marcas de este archivo. Se borrarán cuando lo cierres.", "Reviewed": "Revisado", "all reviewed": "todo revisado", "Clear every Reviewed check in this report?": "¿Quitar todas las marcas de Revisado de este reporte?", "Click to collapse or expand": "Clic para contraer o expandir", "What to do:": "Qué hacer:", "Nothing found. All clear here.": "No se encontró nada. Todo en orden aquí.", "loads last, likely wins": "carga al final, probablemente gana", "identical": "idéntico", "different": "distinto", "These are not valid package files. The game cannot use them, and a broken file can slow loading or cause crashes.": "Estos no son archivos package válidos. El juego no puede usarlos, y un archivo dañado puede hacer lenta la carga o causar cierres inesperados.", "remove them and download a fresh copy.": "quítalos y descarga una copia nueva.", "Part of the file is missing, usually from an interrupted download or a bad unzip.": "Le falta una parte al archivo, casi siempre por una descarga interrumpida o una descompresión mal hecha.", "download these again.": "vuelve a descargarlos.", "These look like normal package files, but there is nothing inside them. The game opens them, finds nothing to use, and carries on without a word, so whatever you installed them for (a default replacement, an object, a mod) never shows up. This usually means a download failed, an archive did not unzip properly, or the file was saved while empty.": "Parecen archivos package normales, pero no tienen nada adentro. El juego los abre, no encuentra nada que usar y sigue sin decir nada, así que lo que querías con ellos (un reemplazo default, un objeto, un mod) nunca aparece. Casi siempre significa que una descarga falló, que un archivo comprimido no se descomprimió bien o que el archivo se guardó vacío.", "download these again from the creator's page. Objects and replacements are usually tens of KB or more, so a new copy of only a few hundred bytes is empty too. In that case unzip the download first or try another browser.": "vuelve a descargarlos desde la página del creador. Los objetos y reemplazos suelen pesar decenas de KB o más, así que una copia nueva de solo unos cientos de bytes también está vacía. En ese caso, descomprime primero la descarga o prueba con otro navegador.", "download these again from the creator's page. Objects and replacements are usually tens of KB or more, so a new copy of only a few hundred bytes is empty too. In that case unzip the download first or try another browser. The Move buttons put the empty files in": "vuelve a descargarlos desde la página del creador. Los objetos y reemplazos suelen pesar decenas de KB o más, así que una copia nueva de solo unos cientos de bytes también está vacía. En ese caso, descomprime primero la descarga o prueba con otro navegador. Los botones para mover ponen los archivos vacíos en", ", in the same folders they had in Downloads, and you can put them back at any time.": ", en las mismas carpetas que tenían en Downloads, y puedes regresarlos cuando quieras.", "Sims 3 and Sims 4 also use .package files, but The Sims 2 cannot read them.": "Los Sims 3 y Los Sims 4 también usan archivos .package, pero Los Sims 2 no pueden leerlos.", "move these out of your Sims 2 Downloads folder.": "sácalos de tu carpeta Downloads de Los Sims 2.", "Zip, rar, 7z and Sims2Pack files do nothing while they sit in Downloads.": "Los archivos zip, rar, 7z y Sims2Pack no hacen nada mientras estén en Downloads.", "unzip them, or install Sims2Pack files with the Clean Installer, then remove the archive.": "descomprímelos, o instala los Sims2Pack con el Clean Installer, y luego quita el archivo comprimido.", "unzip them, or install Sims2Pack files with the Clean Installer, then remove the archive. The Unzip buttons unpack an archive right where it is, never replace a file you already have, and then move the archive to": "descomprímelos, o instala los Sims2Pack con el Clean Installer, y luego quita el archivo comprimido. Los botones para descomprimir abren el archivo justo donde está, nunca reemplazan un archivo que ya tengas y luego mueven el comprimido a", ", in a folder named like the one it came from. For Sims2Pack files, \"Install with Clean Installer\" opens the pack in the Sims2Pack Clean Installer: click Install there once, then close its window. Grim Sweeper then moves the new package files next to where the pack was and puts the pack in": ", en una carpeta con el mismo nombre que la de origen. Para los Sims2Pack, \"Instalar con Clean Installer\" abre el pack en el Sims2Pack Clean Installer: dale clic a Install una sola vez y luego cierra su ventana. Después Grim Sweeper mueve los archivos package nuevos junto a donde estaba el pack y guarda el pack en", "Files with a doubled or changed ending, such as .package.package or .package.off. Files that do not end in .package are not loaded.": "Archivos con la terminación repetida o cambiada, como .package.package o .package.off. Los archivos que no terminan en .package no se cargan.", "Files five or more folders down may not be read by the game, and very long paths can fail on Windows.": "Puede que el juego no lea archivos que están cinco o más carpetas adentro, y las rutas muy largas pueden fallar en Windows.", "move them closer to the top of Downloads.": "muévelos más arriba dentro de Downloads.", "Harmless leftovers: system junk files and empty folders.": "Sobras inofensivas: archivos basura del sistema y carpetas vacías.", "Two or more files change the same piece of game behaviour, and their versions are different. Only one can be used, so part of the other mod will silently stop working.": "Dos o más archivos cambian la misma parte del comportamiento del juego, y sus versiones son distintas. Solo uno puede usarse, así que una parte del otro mod dejará de funcionar sin avisar.", "check whether the files are two versions of the same mod (keep the newer one) or two different mods (check the creators' notes for compatibility). Some mods are designed to override another on purpose, so not every entry here is a problem.": "revisa si los archivos son dos versiones del mismo mod (quédate con la más nueva) o dos mods distintos (revisa las notas de los creadores sobre compatibilidad). Algunos mods están hechos para reemplazar a otro a propósito, así que no todo lo de aquí es un problema.", "Packages with exactly the same file name, sitting in different folders, that carry the same object ID. Almost always one download installed twice, or an old and a new version of it. Only one can show up in the game.": "Packages con exactamente el mismo nombre, en carpetas distintas, que tienen el mismo ID de objeto. Casi siempre es una descarga instalada dos veces, o una versión vieja y una nueva. Solo uno puede aparecer en el juego.", "keep one copy, the newest if they differ.": "quédate con una copia, la más nueva si son distintas.", "Looking for a file you have twice under the same name? When the two copies are exactly alike they are listed in": "¿Buscas un archivo que tienes dos veces con el mismo nombre? Cuando las dos copias son exactamente iguales aparecen en", "or in": "o en", "Packages with related names that carry the same object ID, such as a mod and its v2, a fix, a copy or an alternate version. Only one can show up in the game.": "Packages con nombres relacionados que tienen el mismo ID de objeto, como un mod y su v2, un arreglo, una copia o una versión alternativa. Solo uno puede aparecer en el juego.", "they are probably versions of one thing. Keep the one you want.": "probablemente son versiones de lo mismo. Quédate con la que quieras.", "Packages whose names have nothing in common but carry the same object ID. These are most likely different objects fighting over one ID: only one shows up in the catalogue, or objects swap places in your lots.": "Packages cuyos nombres no tienen nada en común pero tienen el mismo ID de objeto. Lo más probable es que sean objetos distintos peleándose por un ID: solo uno aparece en el catálogo, o los objetos se cambian de lugar en tus solares.", "decide which object you want and take the other out.": "decide qué objeto quieres y saca el otro.", "Two or more files carry the same mesh, texture or other content piece with different contents. The game uses only one of them. This is normal for a fix or an edited version, and a problem when it is an accident.": "Dos o más archivos traen la misma malla, textura u otra pieza de contenido, pero distinta por dentro. El juego usa solo uno. Es normal en un arreglo o una versión editada, y es un problema cuando pasa por accidente.", "if one file is a fixed or newer version of the other, you can usually remove the older one.": "si un archivo es la versión arreglada o más nueva del otro, normalmente puedes quitar el más viejo.", "keep one copy from each group.": "quédate con una copia de cada grupo.", "keep one copy from each group. \"Keep one of each\" leaves the copy in the last folder and takes the others out for testing.": "quédate con una copia de cada grupo. \"Quedarme con uno de cada uno\" deja la copia de la última carpeta y saca las demás para pruebas.", "Files with the same name in different folders that are not the same inside. Often an old and a new version of one download.": "Archivos con el mismo nombre en carpetas distintas que no son iguales por dentro. Muchas veces es una versión vieja y una nueva de la misma descarga.", "compare dates and sizes, and keep the version you want.": "compara fechas y tamaños, y quédate con la versión que quieras.", "Different files that include the very same piece, for example a mesh bundled into more than one download. This is harmless. It is listed so you know the files overlap.": "Archivos distintos que incluyen exactamente la misma pieza, por ejemplo una malla incluida en más de una descarga. Es inofensivo. Aparece aquí para que sepas que esos archivos se enciman.", "Does this conflict with... Paste the name of a mod to see if another file edits the same thing.": "¿Esto choca con...? Pega el nombre de un mod para ver si otro archivo cambia lo mismo.", "Paste a file name, for example: Sim Blender.package": "Pega un nombre de archivo, por ejemplo: Sim Blender.package", "Check for conflicts": "Buscar conflictos", "How it works": "Cómo funciona", "Paste or type the name of a file from your Downloads. The whole name or just a part of it works, with or without \".package\" at the end. If several files match, pick the one you mean from the list.": "Pega o escribe el nombre de un archivo de tu carpeta Downloads. Sirve el nombre completo o solo una parte, con o sin \".package\" al final. Si coinciden varios archivos, elige el que buscas en la lista.", "I then show every other file in your Downloads that carries the same piece of the game: the same behaviour, object ID, mesh or texture. For each one you see whether the two versions are different (a real conflict) or identical (harmless), which file loads last and probably wins, and the names of the shared pieces when they have one.": "Luego te muestro todos los demás archivos de tu Downloads que traen la misma pieza del juego: el mismo comportamiento, ID de objeto, malla o textura. En cada uno ves si las dos versiones son distintas (un conflicto real) o idénticas (inofensivo), qué archivo carga al final y probablemente gana, y los nombres de las piezas compartidas cuando tienen nombre.", "I only compare files that were inside Downloads during this scan. Mods you took out for testing and the game's own files are not included, so use \"Scan again\" after moving things.": "Solo comparo archivos que estaban en Downloads durante este escaneo. Los mods que sacaste para pruebas y los archivos propios del juego no se incluyen, así que usa \"Escanear de nuevo\" después de mover cosas.", "Mod conflict": "Conflicto entre mods", "Another file changes the same game behaviour and the versions are different. Only one can work.": "Otro archivo cambia el mismo comportamiento del juego y las versiones son distintas. Solo uno puede funcionar.", "Same object ID": "Mismo ID de objeto", "These files use the same object ID. Only one of them can show up in the game.": "Estos archivos usan el mismo ID de objeto. Solo uno de ellos puede aparecer en el juego.", "Content replaced": "Contenido reemplazado", "Another file carries the same mesh or texture with different contents. Only one is used.": "Otro archivo trae la misma malla o textura, pero distinta por dentro. Solo se usa una.", "Same name, different content": "Mismo nombre, distinto contenido", "Another file has this name with different content. One may be an old version.": "Otro archivo tiene este nombre con distinto contenido. Uno puede ser una versión vieja.", "Exact copy": "Copia exacta", "An exact copy of this file. Harmless, but one can go.": "Una copia exacta de este archivo. Inofensiva, pero una puede irse.", "Identical shared pieces": "Piezas compartidas idénticas", "These files include the very same pieces. Harmless.": "Estos archivos incluyen exactamente las mismas piezas. Inofensivo.", "The files have exactly the same name.": "Los archivos tienen exactamente el mismo nombre.", "The files have similar names, so they are probably versions of one download.": "Los archivos tienen nombres parecidos, así que probablemente son versiones de la misma descarga.", "The files have different names, so they are probably different objects.": "Los archivos tienen nombres distintos, así que probablemente son objetos distintos.", "No conflict found.": "No se encontró ningún conflicto.", "No other file in your Downloads edits the same thing as this one.": "Ningún otro archivo de tu Downloads cambia lo mismo que este.", "Yes.": "Sí.", "No real conflict.": "Ningún conflicto real.", "Only harmless overlaps found.": "Solo se encontraron coincidencias inofensivas.", "Shared with:": "Compartido con:", "Loads last and probably wins:": "Carga al final y probablemente gana:", "This file loads last, so it probably wins.": "Este archivo carga al final, así que probablemente gana.", "Show in the report": "Ver en el reporte", "No package file in your Downloads has": "Ningún archivo package de tu Downloads tiene", "in its name. Try a shorter part of the name.": "en su nombre. Prueba con una parte más corta del nombre.", "Paste or type a file name first.": "Primero pega o escribe un nombre de archivo.", "Describe the problem and I will write a ready message for an AI chat, with what this scan found about it.": "Describe el problema y te escribo un mensaje listo para un chat de IA, con lo que este escaneo encontró al respecto.", "Example: I installed a replacement for the police car but it does not change": "Ejemplo: instalé un reemplazo para la patrulla de policía pero no cambia", "Make a prompt for an AI chat": "Hacer un prompt para un chat de IA", "Your prompt is ready": "Tu prompt está listo", "Fill in the blanks under \"Details only I know\" (you can type right in the box), then copy it and paste it into an AI chat. A screenshot of the problem helps a lot too. It shows file and folder names from inside Downloads only, never your user name or full paths.": "Llena los espacios en blanco de \"Detalles que solo yo sé\" (puedes escribir directo en el cuadro), luego cópialo y pégalo en un chat de IA. Una captura de pantalla del problema también ayuda mucho. Solo muestra nombres de archivos y carpetas de dentro de Downloads, nunca tu nombre de usuario ni rutas completas.", "Copy prompt": "Copiar prompt", "Our suggestion:": "Nuestra sugerencia:", "paste the prompt into Claude and pick the Fable model. Any AI chat can work, and none of them is always right, so treat the answer as advice: test a change by moving a file out of Downloads, never by deleting it.": "pega el prompt en Claude y elige el modelo Fable. Cualquier chat de IA puede servir, y ninguno tiene siempre la razón, así que toma la respuesta como un consejo: prueba un cambio sacando un archivo de Downloads, nunca borrándolo.", "Write what is going wrong in your own words and mention the item or the creator. I pick out the important words and look for files, folders and objects in your Downloads with those names.": "Escribe con tus palabras qué está fallando y menciona el objeto o el creador. Yo tomo las palabras importantes y busco archivos, carpetas y objetos en tu Downloads con esos nombres.", "Then I write a message you can paste into an AI chat. It holds your problem, what this scan found for the matching files, and the facts about each one: size, which game it is for, the objects inside with their IDs, and the model they use. It also has a few blanks for things only you know, like when the problem happens and what you installed.": "Luego escribo un mensaje que puedes pegar en un chat de IA. Incluye tu problema, lo que este escaneo encontró en los archivos que coinciden y los datos de cada uno: tamaño, para qué juego es, los objetos que tiene con sus IDs y el modelo que usan. También trae unos espacios en blanco para cosas que solo tú sabes, como cuándo pasa el problema y qué instalaste.", "I work offline by matching words, so if the prompt lists no matching files, try the creator's name or part of the real file name and press the button again.": "Trabajo sin internet comparando palabras, así que si el prompt no muestra archivos que coincidan, prueba con el nombre del creador o con parte del nombre real del archivo y vuelve a presionar el botón.", "Describe the problem first.": "Primero describe el problema.", "I could not pick out the name of an item or creator. Add a word or two that would be in the file name.": "No pude identificar el nombre de un objeto o creador. Agrega una o dos palabras que estarían en el nombre del archivo.", "No matching file found": "No se encontró ningún archivo que coincida", "Nothing in your Downloads folder has these words in a file, folder or object name:": "Nada en tu carpeta Downloads tiene estas palabras en el nombre de un archivo, carpeta u objeto:", "The download may not be in this Downloads folder at all, or may be named very differently. Try the creator's name or part of the real file name.": "Puede que la descarga ni siquiera esté en esta carpeta Downloads, o que tenga un nombre muy distinto. Prueba con el nombre del creador o con parte del nombre real del archivo.", "If you installed it as a zip or Sims2Pack, check the section \"Not installed yet\".": "Si lo instalaste como zip o Sims2Pack, revisa la sección \"Aún sin instalar\".", "Probable causes": "Causas probables", "The scan found": "El escaneo", "nothing wrong": "no encontró nada mal", "Loads over it:": "Carga encima de este:", "Other file:": "Otro archivo:", "Other files:": "Otros archivos:", "no findings": "sin hallazgos", "Also worth checking": "También vale la pena revisar", "Copied. Paste it into your AI chat. We suggest Claude with the Fable model.": "Copiado. Pégalo en tu chat de IA. Te sugerimos Claude con el modelo Fable.", "Copied. Paste it into your AI chat.": "Copiado. Pégalo en tu chat de IA.", "Press Ctrl+C to copy the selected text.": "Presiona Ctrl+C para copiar el texto seleccionado.", "This file is cut short, so the game may load only part of it.": "Este archivo está incompleto, así que puede que el juego solo cargue una parte.", "This file is empty inside, so the game loads nothing from it. Download it again.": "Este archivo está vacío por dentro, así que el juego no carga nada de él. Descárgalo de nuevo.", "This file was made for another Sims game. The Sims 2 ignores it.": "Este archivo se hizo para otro juego de Los Sims. Los Sims 2 lo ignoran.", "This is still an archive. The game never loaded what is inside it.": "Esto sigue siendo un archivo comprimido. El juego nunca cargó lo que tiene adentro.", "The name does not end in .package, so the game skips this file.": "El nombre no termina en .package, así que el juego se salta este archivo.", "The path to this file is very long and may fail to load.": "La ruta de este archivo es muy larga y podría no cargar.", "This file sits five or more folders deep and may not be read.": "Este archivo está cinco o más carpetas adentro y puede que no se lea.", "It shares an object ID with another file. Only one of them can show up in the game.": "Comparte un ID de objeto con otro archivo. Solo uno de ellos puede aparecer en el juego.", "Another file has the same name with different content. You may be running an old version.": "Otro archivo tiene el mismo nombre con distinto contenido. Puede que estés usando una versión vieja.", "There is an exact copy of this file. Harmless, but one can go.": "Hay una copia exacta de este archivo. Inofensiva, pero una puede irse.", "It shares identical pieces with another file. Harmless.": "Comparte piezas idénticas con otro archivo. Inofensivo.", "Another file changes the same game behaviour and loads later, so it probably wins. This file may be doing nothing.": "Otro archivo cambia el mismo comportamiento del juego y carga después, así que probablemente gana. Puede que este archivo no esté haciendo nada.", "Another file carries the same mesh or texture and loads later, so it probably wins. This file may be doing nothing.": "Otro archivo trae la misma malla o textura y carga después, así que probablemente gana. Puede que este archivo no esté haciendo nada.", "This file loads last and overrides part of another file. If what you expected comes from the other file, this one is blocking it.": "Este archivo carga al final y reemplaza parte de otro archivo. Si lo que esperabas viene del otro archivo, este lo está bloqueando.", "A replacement only works when nothing else replaces the same thing. Look for a second replacement under a different name or from another creator.": "Un reemplazo solo funciona cuando nada más reemplaza lo mismo. Busca un segundo reemplazo con otro nombre o de otro creador.", "Delete the game cache files (Groups.cache and Accessory.cache in your Sims 2 documents folder), then restart the game.": "Borra los archivos de caché del juego (Groups.cache y Accessory.cache en tu carpeta de documentos de Los Sims 2) y luego reinicia el juego.", "Check the download page: it may need an expansion pack, or it may replace only one version of the item.": "Revisa la página de descarga: puede que necesite una expansión, o que solo reemplace una versión del objeto.", "Make sure custom content is turned on in the game options.": "Asegúrate de que el contenido personalizado esté activado en las opciones del juego.", "Blue flashing or invisible items usually mean a missing mesh or texture. Download the mesh again from the creator's page. A missing piece check is planned for a later version of Grim Sweeper.": "Los objetos que parpadean en azul o son invisibles casi siempre significan que falta una malla o textura. Vuelve a descargar la malla desde la página del creador. Una revisión de piezas faltantes está planeada para una versión futura de Grim Sweeper.", "Take out your newest downloads first. If the crash stops, add them back half at a time until it returns.": "Primero saca tus descargas más nuevas. Si el juego deja de cerrarse, regrésalas de mitad en mitad hasta que vuelva a pasar.", "Delete the game cache files (Groups.cache and Accessory.cache), then restart.": "Borra los archivos de caché del juego (Groups.cache y Accessory.cache) y luego reinicia.", "Items that vanish or swap places usually share an object ID with another download. See the \"Same ID\" sections.": "Los objetos que desaparecen o se cambian de lugar casi siempre comparten un ID de objeto con otra descarga. Revisa las secciones \"Mismo ID\".", "A recolour only shows up when its mesh is also installed.": "Un recolor solo aparece cuando su malla también está instalada.", "Two mods that change the same behaviour cannot both work. See the section \"Mod conflicts\".": "Dos mods que cambian el mismo comportamiento no pueden funcionar los dos. Revisa la sección \"Conflictos entre mods\".", "Check that the mod matches your game version and expansion packs.": "Revisa que el mod sea para tu versión del juego y tus expansiones.", "Broken files and exact copies make loading slower. Clear the red and amber sections first.": "Los archivos dañados y las copias exactas hacen más lenta la carga. Primero limpia las secciones rojas y rosas.", "Take out half of your downloads and test. Repeat with the half that still has the problem until you find the file.": "Saca la mitad de tus descargas y prueba. Repite con la mitad que sigue teniendo el problema hasta encontrar el archivo.", "I play The Sims 2 on PC with custom content and mods. I scanned my Downloads folder with a tool called Grim Sweeper, and I need help finding the cause of a problem.": "Juego Los Sims 2 en PC con contenido personalizado y mods. Escaneé mi carpeta Downloads con una herramienta llamada Grim Sweeper y necesito ayuda para encontrar la causa de un problema.", "MY PROBLEM": "MI PROBLEMA", "DETAILS ONLY I KNOW (I filled these in before sending)": "DETALLES QUE SOLO YO SÉ (los llené antes de enviar)", "- Game edition (Ultimate Collection, Legacy Collection, discs, or Mac Super Collection):": "- Edición del juego (Ultimate Collection, Legacy Collection, discos o Mac Super Collection):", "- When it happens (what my Sim is doing, which NPC, vehicle or event shows up):": "- Cuándo pasa (qué está haciendo mi Sim, qué NPC, vehículo o evento aparece):", "- What I installed for this (file name, creator, and download link if I have it):": "- Qué instalé para esto (nombre del archivo, creador y enlace de descarga si lo tengo):", "- What I already tried:": "- Qué ya intenté:", "- Did I fully close and restart the game after installing (yes / no):": "- ¿Cerré por completo y reinicié el juego después de instalar? (sí / no):", "- Was the problem already happening when I last saved (for example a car or NPC already on its way or parked):": "- ¿El problema ya estaba pasando cuando guardé la última vez? (por ejemplo, un coche o NPC que ya venía en camino o estaba estacionado):", "- I can send a screenshot of the problem: yes / no": "- Puedo mandar una captura de pantalla del problema: sí / no", "WHAT THE SCAN FOUND FOR THE FILES THAT MATCH MY DESCRIPTION": "LO QUE EL ESCANEO ENCONTRÓ EN LOS ARCHIVOS QUE COINCIDEN CON MI DESCRIPCIÓN", "Scan found no problems with the matching files.": "El escaneo no encontró problemas en los archivos que coinciden.", "The tool could not pick out an item or creator name from my description, so it matched no files.": "La herramienta no pudo identificar el nombre de un objeto o creador en mi descripción, así que no encontró archivos.", "FILES THAT MATCH MY DESCRIPTION (paths are inside my Downloads folder, with file size, number of items inside, which game the file is for, the objects inside with their IDs, and the model each object uses)": "ARCHIVOS QUE COINCIDEN CON MI DESCRIPCIÓN (las rutas son dentro de mi carpeta Downloads, con el tamaño del archivo, cuántos elementos tiene, para qué juego es, los objetos que tiene con sus IDs y el modelo que usa cada objeto)", "made for another game, not The Sims 2": "hecho para otro juego, no para Los Sims 2", "not a readable package file": "no es un archivo package legible", "not a .package file, the game skips it": "no es un archivo .package, el juego se lo salta", "Sims 2 package, but empty": "package de Los Sims 2, pero vacío", "Sims 2 package": "package de Los Sims 2", "MY DOWNLOADS FOLDER AT A GLANCE": "MI CARPETA DOWNLOADS DE UN VISTAZO", "WHAT THE SCAN CANNOT SEE": "LO QUE EL ESCANEO NO PUEDE VER", "Missing meshes or textures, which expansion packs I have, my game version, the game's own files, and anything outside the Downloads folder. It also cannot tell which object in the game I am looking at. \"Loads last\" in the findings is the tool's best guess from alphabetical order.": "Mallas o texturas faltantes, qué expansiones tengo, mi versión del juego, los archivos propios del juego y cualquier cosa fuera de la carpeta Downloads. Tampoco puede saber qué objeto del juego estoy viendo. \"Carga al final\" en los hallazgos es la mejor suposición de la herramienta según el orden alfabético.", "COMMON CAUSES WORTH CHECKING": "CAUSAS COMUNES QUE VALE LA PENA REVISAR", "- A download made for another game. The Sims 3 and The Sims 4 also use .package files, and some creators make the same item for several games.": "- Una descarga hecha para otro juego. Los Sims 3 y Los Sims 4 también usan archivos .package, y algunos creadores hacen el mismo objeto para varios juegos.", "- A file far too small for what it should hold. Objects and replacements are usually tens of KB or more, so a file of a few hundred bytes is probably empty or a failed download.": "- Un archivo demasiado pequeño para lo que debería tener. Los objetos y reemplazos suelen pesar decenas de KB o más, así que un archivo de unos cientos de bytes probablemente está vacío o es una descarga fallida.", "- A replacement made for a different object than the one I see. The game often has several objects that share one look. For example, the Law Enforcement carpool, the police who answer calls, and the Pets animal control officer all drive the same police car, and a default replacement only changes the one it was made for.": "- Un reemplazo hecho para un objeto distinto al que veo. El juego muchas veces tiene varios objetos que comparten la misma apariencia. Por ejemplo, el coche de la carrera de Policía, la policía que atiende llamadas y el oficial de control de animales de Mascotas manejan la misma patrulla, y un reemplazo default solo cambia aquel para el que se hizo.", "- Another file that replaces the same thing and loads later. Files that share an object ID replace each other.": "- Otro archivo que reemplaza lo mismo y carga después. Los archivos que comparten un ID de objeto se reemplazan entre sí.", "- A change made while the game was running, or an NPC or car that was already on its way when the game was saved. The game needs a full restart to pick up new downloads.": "- Un cambio hecho mientras el juego estaba abierto, o un NPC o coche que ya venía en camino cuando se guardó el juego. El juego necesita reiniciarse por completo para tomar las descargas nuevas.", "HOW I WOULD LIKE YOU TO HELP": "CÓMO ME GUSTARÍA QUE ME AYUDES", "1. List the most probable causes, most likely first, and say why.": "1. Haz una lista de las causas más probables, la más probable primero, y explica por qué.", "2. Give me step by step checks I can do, in plain language.": "2. Dame revisiones paso a paso que yo pueda hacer, en lenguaje sencillo.", "3. If any details above are missing or you need more information, ask me up to three short questions first.": "3. Si falta algún detalle de arriba o necesitas más información, primero hazme hasta tres preguntas cortas.", "4. If a screenshot would help, ask me for one.": "4. Si una captura de pantalla ayudaría, pídemela.", "5. Do not tell me to delete files. Suggest moving a file out of Downloads to test, so I can put it back.": "5. No me digas que borre archivos. Sugiere sacar un archivo de Downloads para probar, así puedo regresarlo.", "Mods you take out for testing go to:": "Los mods que sacas para pruebas se van a:", "Browse...": "Buscar...", "Use the default folder": "Usar la carpeta predeterminada", "Paste a path": "Pegar una ruta", "Scan again": "Escanear de nuevo", "Scanning...": "Escaneando...", "Paste a folder path, for example D:\\Sims Stuff": "Pega la ruta de una carpeta, por ejemplo D:\\Cosas Sims", "Use this folder": "Usar esta carpeta", "Waiting in your test folder:": "Esperando en tu carpeta de pruebas:", "These files are out of the game for now. Put one back to return it to its original folder in Downloads.": "Estos archivos están fuera del juego por ahora. Regresa uno para devolverlo a su carpeta original en Downloads.", "The \"Take out for testing\" buttons appear when you open the report by running Grim Sweeper, and work while its window stays open.": "Los botones \"Sacar para pruebas\" aparecen cuando abres el reporte ejecutando Grim Sweeper, y funcionan mientras su ventana siga abierta.", "Grim Sweeper is closed. Run it again to move files.": "Grim Sweeper está cerrado. Vuelve a abrirlo para mover archivos.", "Take out for testing": "Sacar para pruebas", "Put back in Downloads": "Regresar a Downloads", "Out for testing": "Fuera para pruebas", "Something went wrong.": "Algo salió mal.", "Back to the default folder.": "De vuelta a la carpeta predeterminada.", "A folder window is opening. It may appear behind this browser window.": "Se está abriendo una ventana para elegir carpeta. Puede aparecer detrás de esta ventana del navegador.", "No folder picked, nothing changed.": "No elegiste ninguna carpeta, no cambió nada.", "Paste a folder path first.": "Primero pega la ruta de una carpeta.", "Nothing left to take out here.": "Ya no queda nada que sacar aquí.", "Nothing here is out for testing.": "Nada de aquí está fuera para pruebas.", "Take out all in this section": "Sacar todo lo de esta sección", "Take out all in this group": "Sacar todo lo de este grupo", "Put all back": "Regresar todo", "Keep one of each, take out the rest": "Quedarme con uno de cada uno, sacar el resto", "Keep the last one, take out the rest": "Quedarme con el último, sacar el resto", "Nothing to do: every group here already has just one copy in Downloads.": "Nada que hacer: cada grupo de aquí ya tiene una sola copia en Downloads.", "Nothing to do: every ID here already has just one file in Downloads.": "Nada que hacer: cada ID de aquí ya tiene un solo archivo en Downloads.", "last folder": "última carpeta", "Move out": "Sacar", "Put back": "Regresar", "Moved out": "Sacado", "All moved out": "Todo sacado", "Unzipped": "Descomprimido", "Unzipping...": "Descomprimiendo...", "Unzip here": "Descomprimir aquí", "All unzipped": "Todo descomprimido", "Done. Press \"Scan again\" to check the new files.": "Listo. Presiona \"Escanear de nuevo\" para revisar los archivos nuevos.", "Install with Clean Installer": "Instalar con Clean Installer", "Put away": "Guardado", "Installed": "Instalado", "Waiting for the Clean Installer window...": "Esperando la ventana del Clean Installer...", "If Windows asks for permission to open the Clean Installer, choose Yes.": "Si Windows pide permiso para abrir el Clean Installer, elige Sí.", "The Clean Installer closed right away and nothing new appeared.": "El Clean Installer se cerró de inmediato y no apareció nada nuevo.", "Nothing new appeared in Downloads, Teleport, LotCatalog or SavedSims, so the pack stays here.": "No apareció nada nuevo en Downloads, Teleport, LotCatalog ni SavedSims, así que el pack se queda aquí.", "If you did install it, use \"Put the pack away\".": "Si sí lo instalaste, usa \"Guardar el pack\".", "Put the pack away": "Guardar el pack", "Sims2Pack Clean Installer:": "Sims2Pack Clean Installer:", "Not found": "No encontrado", "Change folder": "Cambiar carpeta", "Paste the Clean Installer folder, for example D:\\Sims 2 Clean Installer": "Pega la carpeta del Clean Installer, por ejemplo D:\\Sims 2 Clean Installer", "wrong host": "servidor equivocado", "this report is out of date, close it and run Grim Sweeper again": "este reporte ya es viejo, ciérralo y vuelve a abrir Grim Sweeper", "wrong method": "método equivocado", "bad request": "solicitud inválida", "empty path": "ruta vacía", "not a relative path": "no es una ruta relativa", "not a path inside the folder": "no es una ruta dentro de la carpeta", "only .package files can be moved": "solo se pueden mover archivos .package", "the file is no longer there": "el archivo ya no está ahí", "that is not a normal file": "ese no es un archivo normal", "a file with this name is already in the other folder, nothing was moved": "ya hay un archivo con este nombre en la otra carpeta, no se movió nada", "a file with this name is already in Grimsweeper_empty, nothing was moved": "ya hay un archivo con este nombre en Grimsweeper_empty, no se movió nada", "a file with this name is already in Downloads, nothing was moved": "ya hay un archivo con este nombre en Downloads, no se movió nada", "the copy did not match the original": "la copia no coincidió con el original", "no folder chosen": "no elegiste ninguna carpeta", "that is not a full folder path": "esa no es la ruta completa de una carpeta", "that folder does not exist": "esa carpeta no existe", "that folder is inside Downloads, so the game would still load the mods. Pick a folder outside Downloads": "esa carpeta está dentro de Downloads, así que el juego seguiría cargando los mods. Elige una carpeta fuera de Downloads", "that folder contains your Downloads folder. Pick a different one": "esa carpeta contiene tu carpeta Downloads. Elige otra", "I could not open the folder window here. Paste the folder path below.": "No pude abrir la ventana para elegir carpeta aquí. Pega la ruta de la carpeta abajo.", "the archive is no longer there": "el archivo comprimido ya no está ahí", "only .zip, .rar and .7z files can be unpacked here": "aquí solo se pueden descomprimir archivos .zip, .rar y .7z", "the archive is empty, so nothing was unpacked and it stays where it is": "el archivo comprimido está vacío, así que no se descomprimió nada y se queda donde está", "the archive is too large": "el archivo comprimido es demasiado grande", "only .Sims2Pack files can be installed here": "aquí solo se pueden instalar archivos .Sims2Pack", "the Sims2Pack Clean Installer only runs on Windows": "el Sims2Pack Clean Installer solo funciona en Windows", "I could not find the Sims2Pack Clean Installer. Set its folder under \"Not installed yet\"": "No pude encontrar el Sims2Pack Clean Installer. Indica su carpeta en \"Aún sin instalar\"", "Windows asked for permission to open the Clean Installer and the answer was No, so nothing was installed": "Windows pidió permiso para abrir el Clean Installer y la respuesta fue No, así que no se instaló nada", "the Clean Installer needs administrator permission and I could not open it that way. Try running Grim Sweeper itself as administrator (right click, Run as administrator)": "el Clean Installer necesita permiso de administrador y no pude abrirlo así. Prueba ejecutar Grim Sweeper como administrador (clic derecho, Ejecutar como administrador)", "the pack is no longer there": "el pack ya no está ahí", "the Clean Installer stayed open for more than 30 minutes, so I stopped waiting. Nothing was moved": "el Clean Installer estuvo abierto más de 30 minutos, así que dejé de esperar. No se movió nada", "a Clean Installer window is already open. Finish with that one first": "ya hay una ventana del Clean Installer abierta. Termina con esa primero", "not a package file (missing DBPF signature)": "no es un archivo package (le falta la firma DBPF)", "file is cut short (index points past the end of the file)": "el archivo está incompleto (el índice apunta más allá del final del archivo)", "file is empty (0 bytes)": "el archivo está vacío (0 bytes)"}, "pt": {"a Downloads checker for The Sims 2": "um verificador da pasta Downloads do The Sims 2", "Sul sul! Here is what I found in your Downloads.": "Sul sul! Veja o que eu encontrei no seu Downloads.", "package files": "arquivos package", "total size": "tamanho total", "folders": "pastas", "resources inside them": "recursos dentro deles", "things worth a look": "coisas que vale a pena ver", "Language": "Idioma", "Choose where to start:": "Escolha por onde começar:", "Broken or unreadable files": "Arquivos danificados ou ilegíveis", "Files cut short": "Arquivos incompletos", "Empty packages": "Packages vazios", "Files made for another game": "Arquivos feitos para outro jogo", "Not installed yet": "Ainda não instalados", "Switched off or misnamed": "Desativados ou com nome errado", "Buried too deep or path too long": "Escondidos demais ou caminho longo demais", "Tidy up": "Arrumação", "Mod conflicts": "Conflitos entre mods", "Same ID, same file name": "Mesmo ID, mesmo nome de arquivo", "Same ID, similar file names": "Mesmo ID, nomes de arquivo parecidos", "Same ID, different file names": "Mesmo ID, nomes de arquivo diferentes", "Content replaced by another file": "Conteúdo substituído por outro arquivo", "Identical files": "Arquivos idênticos", "Same file name, different content": "Mesmo nome, conteúdo diferente", "Shared pieces that are identical": "Peças compartilhadas idênticas", "Files nobody is looking after: broken, unread or left behind.": "Arquivos que ninguém está cuidando: danificados, não lidos ou abandonados.", "Mods and content that cannot behave together. She has noticed.": "Mods e conteúdos que não sabem se comportar juntos. Ela já percebeu.", "Time to say goodbye to the extra copies.": "Hora de dar tchau para as cópias extras.", "He takes a mod away for testing. Unlike the real one, he brings it back.": "Ele leva um mod para testes. Diferente do de verdade, ele devolve.", "Something is on fire in your game? Describe it and take the problem to an AI chat.": "Tem algo pegando fogo no seu jogo? Descreva e leve o problema para um chat de IA.", "Filter by file or folder name...": "Filtrar por nome de arquivo ou pasta...", "Hide reviewed": "Ocultar revisados", "Clear all checks": "Limpar todas as marcações", "Collapse all": "Recolher tudo", "Expand all": "Expandir tudo", "Your browser is not saving checks for this file, they will reset when you close it.": "Seu navegador não está salvando as marcações deste arquivo, elas vão sumir quando você fechá-lo.", "Reviewed": "Revisado", "all reviewed": "tudo revisado", "Clear every Reviewed check in this report?": "Limpar todas as marcações de Revisado deste relatório?", "Click to collapse or expand": "Clique para recolher ou expandir", "What to do:": "O que fazer:", "Nothing found. All clear here.": "Nada encontrado. Tudo certo aqui.", "loads last, likely wins": "carrega por último, provavelmente vence", "identical": "idêntico", "different": "diferente", "These are not valid package files. The game cannot use them, and a broken file can slow loading or cause crashes.": "Estes não são arquivos package válidos. O jogo não consegue usá-los, e um arquivo danificado pode deixar o carregamento lento ou causar travamentos.", "remove them and download a fresh copy.": "remova-os e baixe uma cópia nova.", "Part of the file is missing, usually from an interrupted download or a bad unzip.": "Falta uma parte do arquivo, geralmente por um download interrompido ou uma descompactação ruim.", "download these again.": "baixe-os de novo.", "These look like normal package files, but there is nothing inside them. The game opens them, finds nothing to use, and carries on without a word, so whatever you installed them for (a default replacement, an object, a mod) never shows up. This usually means a download failed, an archive did not unzip properly, or the file was saved while empty.": "Parecem arquivos package normais, mas não há nada dentro deles. O jogo os abre, não encontra nada para usar e segue sem dizer nada, então aquilo para o que você os instalou (um substituto default, um objeto, um mod) nunca aparece. Isso geralmente significa que um download falhou, que um arquivo compactado não foi descompactado direito ou que o arquivo foi salvo vazio.", "download these again from the creator's page. Objects and replacements are usually tens of KB or more, so a new copy of only a few hundred bytes is empty too. In that case unzip the download first or try another browser.": "baixe-os de novo da página do criador. Objetos e substitutos costumam ter dezenas de KB ou mais, então uma cópia nova de só algumas centenas de bytes também está vazia. Nesse caso, descompacte o download primeiro ou tente outro navegador.", "download these again from the creator's page. Objects and replacements are usually tens of KB or more, so a new copy of only a few hundred bytes is empty too. In that case unzip the download first or try another browser. The Move buttons put the empty files in": "baixe-os de novo da página do criador. Objetos e substitutos costumam ter dezenas de KB ou mais, então uma cópia nova de só algumas centenas de bytes também está vazia. Nesse caso, descompacte o download primeiro ou tente outro navegador. Os botões de mover colocam os arquivos vazios em", ", in the same folders they had in Downloads, and you can put them back at any time.": ", nas mesmas pastas que tinham no Downloads, e você pode devolvê-los quando quiser.", "Sims 3 and Sims 4 also use .package files, but The Sims 2 cannot read them.": "The Sims 3 e The Sims 4 também usam arquivos .package, mas o The Sims 2 não consegue lê-los.", "move these out of your Sims 2 Downloads folder.": "tire-os da sua pasta Downloads do The Sims 2.", "Zip, rar, 7z and Sims2Pack files do nothing while they sit in Downloads.": "Arquivos zip, rar, 7z e Sims2Pack não fazem nada enquanto estão no Downloads.", "unzip them, or install Sims2Pack files with the Clean Installer, then remove the archive.": "descompacte-os, ou instale os Sims2Pack com o Clean Installer, e depois remova o arquivo compactado.", "unzip them, or install Sims2Pack files with the Clean Installer, then remove the archive. The Unzip buttons unpack an archive right where it is, never replace a file you already have, and then move the archive to": "descompacte-os, ou instale os Sims2Pack com o Clean Installer, e depois remova o arquivo compactado. Os botões de descompactar abrem o arquivo compactado onde ele está, nunca substituem um arquivo que você já tem, e depois movem o arquivo compactado para", ", in a folder named like the one it came from. For Sims2Pack files, \"Install with Clean Installer\" opens the pack in the Sims2Pack Clean Installer: click Install there once, then close its window. Grim Sweeper then moves the new package files next to where the pack was and puts the pack in": ", numa pasta com o mesmo nome da de origem. Para arquivos Sims2Pack, \"Instalar com o Clean Installer\" abre o pack no Sims2Pack Clean Installer: clique em Install uma vez e depois feche a janela. Em seguida o Grim Sweeper move os novos arquivos package para junto de onde estava o pack e guarda o pack em", "Files with a doubled or changed ending, such as .package.package or .package.off. Files that do not end in .package are not loaded.": "Arquivos com a terminação repetida ou trocada, como .package.package ou .package.off. Arquivos que não terminam em .package não são carregados.", "Files five or more folders down may not be read by the game, and very long paths can fail on Windows.": "O jogo pode não ler arquivos que estão cinco ou mais pastas para dentro, e caminhos muito longos podem falhar no Windows.", "move them closer to the top of Downloads.": "mova-os para mais perto do topo do Downloads.", "Harmless leftovers: system junk files and empty folders.": "Sobras inofensivas: arquivos de lixo do sistema e pastas vazias.", "Two or more files change the same piece of game behaviour, and their versions are different. Only one can be used, so part of the other mod will silently stop working.": "Dois ou mais arquivos mudam a mesma parte do comportamento do jogo, e as versões são diferentes. Só um pode ser usado, então parte do outro mod vai parar de funcionar sem avisar.", "check whether the files are two versions of the same mod (keep the newer one) or two different mods (check the creators' notes for compatibility). Some mods are designed to override another on purpose, so not every entry here is a problem.": "veja se os arquivos são duas versões do mesmo mod (fique com a mais nova) ou dois mods diferentes (veja as notas dos criadores sobre compatibilidade). Alguns mods são feitos para substituir outro de propósito, então nem tudo aqui é um problema.", "Packages with exactly the same file name, sitting in different folders, that carry the same object ID. Almost always one download installed twice, or an old and a new version of it. Only one can show up in the game.": "Packages com exatamente o mesmo nome, em pastas diferentes, que têm o mesmo ID de objeto. Quase sempre é um download instalado duas vezes, ou uma versão antiga e uma nova. Só um pode aparecer no jogo.", "keep one copy, the newest if they differ.": "fique com uma cópia, a mais nova se forem diferentes.", "Looking for a file you have twice under the same name? When the two copies are exactly alike they are listed in": "Procurando um arquivo que você tem duas vezes com o mesmo nome? Quando as duas cópias são exatamente iguais, elas aparecem em", "or in": "ou em", "Packages with related names that carry the same object ID, such as a mod and its v2, a fix, a copy or an alternate version. Only one can show up in the game.": "Packages com nomes relacionados que têm o mesmo ID de objeto, como um mod e sua v2, uma correção, uma cópia ou uma versão alternativa. Só um pode aparecer no jogo.", "they are probably versions of one thing. Keep the one you want.": "provavelmente são versões da mesma coisa. Fique com a que você quiser.", "Packages whose names have nothing in common but carry the same object ID. These are most likely different objects fighting over one ID: only one shows up in the catalogue, or objects swap places in your lots.": "Packages cujos nomes não têm nada em comum, mas que têm o mesmo ID de objeto. O mais provável é que sejam objetos diferentes brigando por um ID: só um aparece no catálogo, ou os objetos trocam de lugar nos seus lotes.", "decide which object you want and take the other out.": "decida qual objeto você quer e tire o outro.", "Two or more files carry the same mesh, texture or other content piece with different contents. The game uses only one of them. This is normal for a fix or an edited version, and a problem when it is an accident.": "Dois ou mais arquivos trazem a mesma malha, textura ou outra peça de conteúdo, mas diferente por dentro. O jogo usa só um deles. Isso é normal numa correção ou versão editada, e um problema quando é por acidente.", "if one file is a fixed or newer version of the other, you can usually remove the older one.": "se um arquivo for a versão corrigida ou mais nova do outro, normalmente dá para remover o mais antigo.", "keep one copy from each group.": "fique com uma cópia de cada grupo.", "keep one copy from each group. \"Keep one of each\" leaves the copy in the last folder and takes the others out for testing.": "fique com uma cópia de cada grupo. \"Manter um de cada\" deixa a cópia da última pasta e retira as outras para teste.", "Files with the same name in different folders that are not the same inside. Often an old and a new version of one download.": "Arquivos com o mesmo nome em pastas diferentes que não são iguais por dentro. Muitas vezes é uma versão antiga e uma nova do mesmo download.", "compare dates and sizes, and keep the version you want.": "compare datas e tamanhos, e fique com a versão que você quiser.", "Different files that include the very same piece, for example a mesh bundled into more than one download. This is harmless. It is listed so you know the files overlap.": "Arquivos diferentes que incluem exatamente a mesma peça, por exemplo uma malha incluída em mais de um download. Isso é inofensivo. Aparece aqui para você saber que os arquivos se sobrepõem.", "Does this conflict with... Paste the name of a mod to see if another file edits the same thing.": "Isto conflita com...? Cole o nome de um mod para ver se outro arquivo muda a mesma coisa.", "Paste a file name, for example: Sim Blender.package": "Cole um nome de arquivo, por exemplo: Sim Blender.package", "Check for conflicts": "Procurar conflitos", "How it works": "Como funciona", "Paste or type the name of a file from your Downloads. The whole name or just a part of it works, with or without \".package\" at the end. If several files match, pick the one you mean from the list.": "Cole ou digite o nome de um arquivo do seu Downloads. Serve o nome inteiro ou só uma parte, com ou sem \".package\" no final. Se vários arquivos corresponderem, escolha o certo na lista.", "I then show every other file in your Downloads that carries the same piece of the game: the same behaviour, object ID, mesh or texture. For each one you see whether the two versions are different (a real conflict) or identical (harmless), which file loads last and probably wins, and the names of the shared pieces when they have one.": "Depois eu mostro todos os outros arquivos do seu Downloads que trazem a mesma peça do jogo: o mesmo comportamento, ID de objeto, malha ou textura. Para cada um você vê se as duas versões são diferentes (um conflito real) ou idênticas (inofensivo), qual arquivo carrega por último e provavelmente vence, e os nomes das peças compartilhadas quando elas têm nome.", "I only compare files that were inside Downloads during this scan. Mods you took out for testing and the game's own files are not included, so use \"Scan again\" after moving things.": "Eu só comparo arquivos que estavam no Downloads durante esta verificação. Mods que você retirou para teste e os arquivos do próprio jogo não entram, então use \"Verificar de novo\" depois de mover coisas.", "Mod conflict": "Conflito entre mods", "Another file changes the same game behaviour and the versions are different. Only one can work.": "Outro arquivo muda o mesmo comportamento do jogo e as versões são diferentes. Só um pode funcionar.", "Same object ID": "Mesmo ID de objeto", "These files use the same object ID. Only one of them can show up in the game.": "Estes arquivos usam o mesmo ID de objeto. Só um deles pode aparecer no jogo.", "Content replaced": "Conteúdo substituído", "Another file carries the same mesh or texture with different contents. Only one is used.": "Outro arquivo traz a mesma malha ou textura, mas diferente por dentro. Só uma é usada.", "Same name, different content": "Mesmo nome, conteúdo diferente", "Another file has this name with different content. One may be an old version.": "Outro arquivo tem este nome com conteúdo diferente. Um pode ser uma versão antiga.", "Exact copy": "Cópia exata", "An exact copy of this file. Harmless, but one can go.": "Uma cópia exata deste arquivo. Inofensiva, mas uma pode sair.", "Identical shared pieces": "Peças compartilhadas idênticas", "These files include the very same pieces. Harmless.": "Estes arquivos incluem exatamente as mesmas peças. Inofensivo.", "The files have exactly the same name.": "Os arquivos têm exatamente o mesmo nome.", "The files have similar names, so they are probably versions of one download.": "Os arquivos têm nomes parecidos, então provavelmente são versões do mesmo download.", "The files have different names, so they are probably different objects.": "Os arquivos têm nomes diferentes, então provavelmente são objetos diferentes.", "No conflict found.": "Nenhum conflito encontrado.", "No other file in your Downloads edits the same thing as this one.": "Nenhum outro arquivo do seu Downloads muda a mesma coisa que este.", "Yes.": "Sim.", "No real conflict.": "Nenhum conflito real.", "Only harmless overlaps found.": "Só foram encontradas sobreposições inofensivas.", "Shared with:": "Compartilhado com:", "Loads last and probably wins:": "Carrega por último e provavelmente vence:", "This file loads last, so it probably wins.": "Este arquivo carrega por último, então provavelmente vence.", "Show in the report": "Ver no relatório", "No package file in your Downloads has": "Nenhum arquivo package do seu Downloads tem", "in its name. Try a shorter part of the name.": "no nome. Tente uma parte menor do nome.", "Paste or type a file name first.": "Primeiro cole ou digite um nome de arquivo.", "Describe the problem and I will write a ready message for an AI chat, with what this scan found about it.": "Descreva o problema e eu escrevo uma mensagem pronta para um chat de IA, com o que esta verificação encontrou sobre ele.", "Example: I installed a replacement for the police car but it does not change": "Exemplo: instalei um substituto para o carro de polícia mas ele não muda", "Make a prompt for an AI chat": "Fazer um prompt para um chat de IA", "Your prompt is ready": "Seu prompt está pronto", "Fill in the blanks under \"Details only I know\" (you can type right in the box), then copy it and paste it into an AI chat. A screenshot of the problem helps a lot too. It shows file and folder names from inside Downloads only, never your user name or full paths.": "Preencha os espaços em \"Detalhes que só eu sei\" (dá para digitar direto na caixa), depois copie e cole num chat de IA. Uma captura de tela do problema também ajuda muito. Ele mostra só nomes de arquivos e pastas de dentro do Downloads, nunca seu nome de usuário ou caminhos completos.", "Copy prompt": "Copiar prompt", "Our suggestion:": "Nossa sugestão:", "paste the prompt into Claude and pick the Fable model. Any AI chat can work, and none of them is always right, so treat the answer as advice: test a change by moving a file out of Downloads, never by deleting it.": "cole o prompt no Claude e escolha o modelo Fable. Qualquer chat de IA pode servir, e nenhum está sempre certo, então trate a resposta como um conselho: teste uma mudança tirando um arquivo do Downloads, nunca apagando.", "Write what is going wrong in your own words and mention the item or the creator. I pick out the important words and look for files, folders and objects in your Downloads with those names.": "Escreva com suas palavras o que está dando errado e mencione o item ou o criador. Eu pego as palavras importantes e procuro arquivos, pastas e objetos no seu Downloads com esses nomes.", "Then I write a message you can paste into an AI chat. It holds your problem, what this scan found for the matching files, and the facts about each one: size, which game it is for, the objects inside with their IDs, and the model they use. It also has a few blanks for things only you know, like when the problem happens and what you installed.": "Depois eu escrevo uma mensagem que você pode colar num chat de IA. Ela traz seu problema, o que esta verificação encontrou nos arquivos correspondentes e os dados de cada um: tamanho, para qual jogo é, os objetos dentro com seus IDs e o modelo que usam. Também tem alguns espaços para coisas que só você sabe, como quando o problema acontece e o que você instalou.", "I work offline by matching words, so if the prompt lists no matching files, try the creator's name or part of the real file name and press the button again.": "Eu trabalho offline comparando palavras, então se o prompt não listar arquivos correspondentes, tente o nome do criador ou parte do nome real do arquivo e clique no botão de novo.", "Describe the problem first.": "Primeiro descreva o problema.", "I could not pick out the name of an item or creator. Add a word or two that would be in the file name.": "Não consegui identificar o nome de um item ou criador. Adicione uma ou duas palavras que estariam no nome do arquivo.", "No matching file found": "Nenhum arquivo correspondente encontrado", "Nothing in your Downloads folder has these words in a file, folder or object name:": "Nada no seu Downloads tem estas palavras no nome de um arquivo, pasta ou objeto:", "The download may not be in this Downloads folder at all, or may be named very differently. Try the creator's name or part of the real file name.": "Talvez o download nem esteja nesta pasta Downloads, ou tenha um nome bem diferente. Tente o nome do criador ou parte do nome real do arquivo.", "If you installed it as a zip or Sims2Pack, check the section \"Not installed yet\".": "Se você instalou como zip ou Sims2Pack, veja a seção \"Ainda não instalados\".", "Probable causes": "Causas prováveis", "The scan found": "A verificação", "nothing wrong": "não encontrou nada de errado", "Loads over it:": "Carrega por cima dele:", "Other file:": "Outro arquivo:", "Other files:": "Outros arquivos:", "no findings": "sem resultados", "Also worth checking": "Também vale a pena ver", "Copied. Paste it into your AI chat. We suggest Claude with the Fable model.": "Copiado. Cole no seu chat de IA. Sugerimos o Claude com o modelo Fable.", "Copied. Paste it into your AI chat.": "Copiado. Cole no seu chat de IA.", "Press Ctrl+C to copy the selected text.": "Pressione Ctrl+C para copiar o texto selecionado.", "This file is cut short, so the game may load only part of it.": "Este arquivo está incompleto, então o jogo pode carregar só uma parte dele.", "This file is empty inside, so the game loads nothing from it. Download it again.": "Este arquivo está vazio por dentro, então o jogo não carrega nada dele. Baixe de novo.", "This file was made for another Sims game. The Sims 2 ignores it.": "Este arquivo foi feito para outro jogo The Sims. O The Sims 2 o ignora.", "This is still an archive. The game never loaded what is inside it.": "Isto ainda é um arquivo compactado. O jogo nunca carregou o que tem dentro.", "The name does not end in .package, so the game skips this file.": "O nome não termina em .package, então o jogo pula este arquivo.", "The path to this file is very long and may fail to load.": "O caminho deste arquivo é muito longo e pode não carregar.", "This file sits five or more folders deep and may not be read.": "Este arquivo está cinco ou mais pastas para dentro e pode não ser lido.", "It shares an object ID with another file. Only one of them can show up in the game.": "Ele compartilha um ID de objeto com outro arquivo. Só um deles pode aparecer no jogo.", "Another file has the same name with different content. You may be running an old version.": "Outro arquivo tem o mesmo nome com conteúdo diferente. Talvez você esteja usando uma versão antiga.", "There is an exact copy of this file. Harmless, but one can go.": "Existe uma cópia exata deste arquivo. Inofensiva, mas uma pode sair.", "It shares identical pieces with another file. Harmless.": "Ele compartilha peças idênticas com outro arquivo. Inofensivo.", "Another file changes the same game behaviour and loads later, so it probably wins. This file may be doing nothing.": "Outro arquivo muda o mesmo comportamento do jogo e carrega depois, então provavelmente vence. Este arquivo talvez não esteja fazendo nada.", "Another file carries the same mesh or texture and loads later, so it probably wins. This file may be doing nothing.": "Outro arquivo traz a mesma malha ou textura e carrega depois, então provavelmente vence. Este arquivo talvez não esteja fazendo nada.", "This file loads last and overrides part of another file. If what you expected comes from the other file, this one is blocking it.": "Este arquivo carrega por último e substitui parte de outro arquivo. Se o que você esperava vem do outro arquivo, este está bloqueando.", "A replacement only works when nothing else replaces the same thing. Look for a second replacement under a different name or from another creator.": "Um substituto só funciona quando nada mais substitui a mesma coisa. Procure um segundo substituto com outro nome ou de outro criador.", "Delete the game cache files (Groups.cache and Accessory.cache in your Sims 2 documents folder), then restart the game.": "Apague os arquivos de cache do jogo (Groups.cache e Accessory.cache na sua pasta de documentos do The Sims 2) e depois reinicie o jogo.", "Check the download page: it may need an expansion pack, or it may replace only one version of the item.": "Veja a página de download: pode precisar de uma expansão, ou substituir só uma versão do item.", "Make sure custom content is turned on in the game options.": "Confira se o conteúdo personalizado está ativado nas opções do jogo.", "Blue flashing or invisible items usually mean a missing mesh or texture. Download the mesh again from the creator's page. A missing piece check is planned for a later version of Grim Sweeper.": "Itens piscando em azul ou invisíveis geralmente significam que falta uma malha ou textura. Baixe a malha de novo da página do criador. Uma verificação de peças faltando está planejada para uma versão futura do Grim Sweeper.", "Take out your newest downloads first. If the crash stops, add them back half at a time until it returns.": "Tire primeiro seus downloads mais novos. Se o travamento parar, devolva-os metade por vez até ele voltar.", "Delete the game cache files (Groups.cache and Accessory.cache), then restart.": "Apague os arquivos de cache do jogo (Groups.cache e Accessory.cache) e depois reinicie.", "Items that vanish or swap places usually share an object ID with another download. See the \"Same ID\" sections.": "Itens que somem ou trocam de lugar geralmente compartilham um ID de objeto com outro download. Veja as seções \"Mesmo ID\".", "A recolour only shows up when its mesh is also installed.": "Uma recolor só aparece quando a malha dela também está instalada.", "Two mods that change the same behaviour cannot both work. See the section \"Mod conflicts\".": "Dois mods que mudam o mesmo comportamento não podem funcionar juntos. Veja a seção \"Conflitos entre mods\".", "Check that the mod matches your game version and expansion packs.": "Confira se o mod combina com a sua versão do jogo e suas expansões.", "Broken files and exact copies make loading slower. Clear the red and amber sections first.": "Arquivos danificados e cópias exatas deixam o carregamento mais lento. Limpe primeiro as seções vermelhas e rosas.", "Take out half of your downloads and test. Repeat with the half that still has the problem until you find the file.": "Tire metade dos seus downloads e teste. Repita com a metade que ainda tem o problema até achar o arquivo.", "I play The Sims 2 on PC with custom content and mods. I scanned my Downloads folder with a tool called Grim Sweeper, and I need help finding the cause of a problem.": "Eu jogo The Sims 2 no PC com conteúdo personalizado e mods. Verifiquei minha pasta Downloads com uma ferramenta chamada Grim Sweeper e preciso de ajuda para achar a causa de um problema.", "MY PROBLEM": "MEU PROBLEMA", "DETAILS ONLY I KNOW (I filled these in before sending)": "DETALHES QUE SÓ EU SEI (preenchi antes de enviar)", "- Game edition (Ultimate Collection, Legacy Collection, discs, or Mac Super Collection):": "- Edição do jogo (Ultimate Collection, Legacy Collection, discos ou Mac Super Collection):", "- When it happens (what my Sim is doing, which NPC, vehicle or event shows up):": "- Quando acontece (o que meu Sim está fazendo, qual NPC, veículo ou evento aparece):", "- What I installed for this (file name, creator, and download link if I have it):": "- O que eu instalei para isso (nome do arquivo, criador e link de download se eu tiver):", "- What I already tried:": "- O que eu já tentei:", "- Did I fully close and restart the game after installing (yes / no):": "- Fechei completamente e reiniciei o jogo depois de instalar (sim / não):", "- Was the problem already happening when I last saved (for example a car or NPC already on its way or parked):": "- O problema já estava acontecendo quando salvei pela última vez (por exemplo, um carro ou NPC já a caminho ou estacionado):", "- I can send a screenshot of the problem: yes / no": "- Posso mandar uma captura de tela do problema: sim / não", "WHAT THE SCAN FOUND FOR THE FILES THAT MATCH MY DESCRIPTION": "O QUE A VERIFICAÇÃO ENCONTROU NOS ARQUIVOS QUE CORRESPONDEM À MINHA DESCRIÇÃO", "Scan found no problems with the matching files.": "A verificação não encontrou problemas nos arquivos correspondentes.", "The tool could not pick out an item or creator name from my description, so it matched no files.": "A ferramenta não conseguiu identificar o nome de um item ou criador na minha descrição, então não encontrou arquivos.", "FILES THAT MATCH MY DESCRIPTION (paths are inside my Downloads folder, with file size, number of items inside, which game the file is for, the objects inside with their IDs, and the model each object uses)": "ARQUIVOS QUE CORRESPONDEM À MINHA DESCRIÇÃO (os caminhos são dentro da minha pasta Downloads, com o tamanho do arquivo, quantos itens tem dentro, para qual jogo é, os objetos dentro com seus IDs e o modelo que cada objeto usa)", "made for another game, not The Sims 2": "feito para outro jogo, não para o The Sims 2", "not a readable package file": "não é um arquivo package legível", "not a .package file, the game skips it": "não é um arquivo .package, o jogo o ignora", "Sims 2 package, but empty": "package do The Sims 2, mas vazio", "Sims 2 package": "package do The Sims 2", "MY DOWNLOADS FOLDER AT A GLANCE": "MINHA PASTA DOWNLOADS EM RESUMO", "WHAT THE SCAN CANNOT SEE": "O QUE A VERIFICAÇÃO NÃO CONSEGUE VER", "Missing meshes or textures, which expansion packs I have, my game version, the game's own files, and anything outside the Downloads folder. It also cannot tell which object in the game I am looking at. \"Loads last\" in the findings is the tool's best guess from alphabetical order.": "Malhas ou texturas faltando, quais expansões eu tenho, a versão do meu jogo, os arquivos do próprio jogo e qualquer coisa fora da pasta Downloads. Ela também não sabe qual objeto do jogo eu estou vendo. \"Carrega por último\" nos resultados é o melhor palpite da ferramenta pela ordem alfabética.", "COMMON CAUSES WORTH CHECKING": "CAUSAS COMUNS QUE VALE A PENA CONFERIR", "- A download made for another game. The Sims 3 and The Sims 4 also use .package files, and some creators make the same item for several games.": "- Um download feito para outro jogo. The Sims 3 e The Sims 4 também usam arquivos .package, e alguns criadores fazem o mesmo item para vários jogos.", "- A file far too small for what it should hold. Objects and replacements are usually tens of KB or more, so a file of a few hundred bytes is probably empty or a failed download.": "- Um arquivo pequeno demais para o que deveria ter. Objetos e substitutos costumam ter dezenas de KB ou mais, então um arquivo de algumas centenas de bytes provavelmente está vazio ou é um download que falhou.", "- A replacement made for a different object than the one I see. The game often has several objects that share one look. For example, the Law Enforcement carpool, the police who answer calls, and the Pets animal control officer all drive the same police car, and a default replacement only changes the one it was made for.": "- Um substituto feito para um objeto diferente do que eu vejo. O jogo muitas vezes tem vários objetos que compartilham a mesma aparência. Por exemplo, a carona da carreira policial, a polícia que atende chamados e o agente de controle de animais do Bichos de Estimação dirigem o mesmo carro de polícia, e um substituto default só muda aquele para o qual foi feito.", "- Another file that replaces the same thing and loads later. Files that share an object ID replace each other.": "- Outro arquivo que substitui a mesma coisa e carrega depois. Arquivos que compartilham um ID de objeto substituem uns aos outros.", "- A change made while the game was running, or an NPC or car that was already on its way when the game was saved. The game needs a full restart to pick up new downloads.": "- Uma mudança feita com o jogo aberto, ou um NPC ou carro que já estava a caminho quando o jogo foi salvo. O jogo precisa ser reiniciado por completo para pegar downloads novos.", "HOW I WOULD LIKE YOU TO HELP": "COMO EU GOSTARIA QUE VOCÊ AJUDASSE", "1. List the most probable causes, most likely first, and say why.": "1. Liste as causas mais prováveis, da mais provável para a menos, e diga por quê.", "2. Give me step by step checks I can do, in plain language.": "2. Me dê verificações passo a passo que eu possa fazer, em linguagem simples.", "3. If any details above are missing or you need more information, ask me up to three short questions first.": "3. Se faltar algum detalhe acima ou você precisar de mais informação, me faça primeiro até três perguntas curtas.", "4. If a screenshot would help, ask me for one.": "4. Se uma captura de tela ajudar, peça uma.", "5. Do not tell me to delete files. Suggest moving a file out of Downloads to test, so I can put it back.": "5. Não me diga para apagar arquivos. Sugira tirar um arquivo do Downloads para testar, assim eu posso devolvê-lo.", "Mods you take out for testing go to:": "Os mods que você retira para teste vão para:", "Browse...": "Procurar...", "Use the default folder": "Usar a pasta padrão", "Paste a path": "Colar um caminho", "Scan again": "Verificar de novo", "Scanning...": "Verificando...", "Paste a folder path, for example D:\\Sims Stuff": "Cole o caminho de uma pasta, por exemplo D:\\Coisas Sims", "Use this folder": "Usar esta pasta", "Waiting in your test folder:": "Esperando na sua pasta de teste:", "These files are out of the game for now. Put one back to return it to its original folder in Downloads.": "Estes arquivos estão fora do jogo por enquanto. Devolva um para levá-lo de volta à pasta original no Downloads.", "The \"Take out for testing\" buttons appear when you open the report by running Grim Sweeper, and work while its window stays open.": "Os botões \"Retirar para teste\" aparecem quando você abre o relatório executando o Grim Sweeper, e funcionam enquanto a janela dele estiver aberta.", "Grim Sweeper is closed. Run it again to move files.": "O Grim Sweeper está fechado. Abra de novo para mover arquivos.", "Take out for testing": "Retirar para teste", "Put back in Downloads": "Devolver ao Downloads", "Out for testing": "Fora para teste", "Something went wrong.": "Algo deu errado.", "Back to the default folder.": "De volta à pasta padrão.", "A folder window is opening. It may appear behind this browser window.": "Uma janela de pasta está abrindo. Ela pode aparecer atrás desta janela do navegador.", "No folder picked, nothing changed.": "Nenhuma pasta escolhida, nada mudou.", "Paste a folder path first.": "Primeiro cole o caminho de uma pasta.", "Nothing left to take out here.": "Não sobrou nada para retirar aqui.", "Nothing here is out for testing.": "Nada daqui está fora para teste.", "Take out all in this section": "Retirar tudo desta seção", "Take out all in this group": "Retirar tudo deste grupo", "Put all back": "Devolver tudo", "Keep one of each, take out the rest": "Manter um de cada, retirar o resto", "Keep the last one, take out the rest": "Manter o último, retirar o resto", "Nothing to do: every group here already has just one copy in Downloads.": "Nada a fazer: cada grupo aqui já tem só uma cópia no Downloads.", "Nothing to do: every ID here already has just one file in Downloads.": "Nada a fazer: cada ID aqui já tem só um arquivo no Downloads.", "last folder": "última pasta", "Move out": "Retirar", "Put back": "Devolver", "Moved out": "Retirado", "All moved out": "Tudo retirado", "Unzipped": "Descompactado", "Unzipping...": "Descompactando...", "Unzip here": "Descompactar aqui", "All unzipped": "Tudo descompactado", "Done. Press \"Scan again\" to check the new files.": "Pronto. Clique em \"Verificar de novo\" para conferir os arquivos novos.", "Install with Clean Installer": "Instalar com o Clean Installer", "Put away": "Guardado", "Installed": "Instalado", "Waiting for the Clean Installer window...": "Esperando a janela do Clean Installer...", "If Windows asks for permission to open the Clean Installer, choose Yes.": "Se o Windows pedir permissão para abrir o Clean Installer, escolha Sim.", "The Clean Installer closed right away and nothing new appeared.": "O Clean Installer fechou na hora e nada novo apareceu.", "Nothing new appeared in Downloads, Teleport, LotCatalog or SavedSims, so the pack stays here.": "Nada novo apareceu em Downloads, Teleport, LotCatalog ou SavedSims, então o pack fica aqui.", "If you did install it, use \"Put the pack away\".": "Se você instalou mesmo assim, use \"Guardar o pack\".", "Put the pack away": "Guardar o pack", "Sims2Pack Clean Installer:": "Sims2Pack Clean Installer:", "Not found": "Não encontrado", "Change folder": "Mudar pasta", "Paste the Clean Installer folder, for example D:\\Sims 2 Clean Installer": "Cole a pasta do Clean Installer, por exemplo D:\\Sims 2 Clean Installer", "wrong host": "servidor errado", "this report is out of date, close it and run Grim Sweeper again": "este relatório está desatualizado, feche-o e abra o Grim Sweeper de novo", "wrong method": "método errado", "bad request": "pedido inválido", "empty path": "caminho vazio", "not a relative path": "não é um caminho relativo", "not a path inside the folder": "não é um caminho dentro da pasta", "only .package files can be moved": "só arquivos .package podem ser movidos", "the file is no longer there": "o arquivo não está mais lá", "that is not a normal file": "isso não é um arquivo normal", "a file with this name is already in the other folder, nothing was moved": "já existe um arquivo com este nome na outra pasta, nada foi movido", "a file with this name is already in Grimsweeper_empty, nothing was moved": "já existe um arquivo com este nome em Grimsweeper_empty, nada foi movido", "a file with this name is already in Downloads, nothing was moved": "já existe um arquivo com este nome no Downloads, nada foi movido", "the copy did not match the original": "a cópia não ficou igual ao original", "no folder chosen": "nenhuma pasta escolhida", "that is not a full folder path": "isso não é o caminho completo de uma pasta", "that folder does not exist": "essa pasta não existe", "that folder is inside Downloads, so the game would still load the mods. Pick a folder outside Downloads": "essa pasta está dentro do Downloads, então o jogo continuaria carregando os mods. Escolha uma pasta fora do Downloads", "that folder contains your Downloads folder. Pick a different one": "essa pasta contém sua pasta Downloads. Escolha outra", "I could not open the folder window here. Paste the folder path below.": "Não consegui abrir a janela de pasta aqui. Cole o caminho da pasta abaixo.", "the archive is no longer there": "o arquivo compactado não está mais lá", "only .zip, .rar and .7z files can be unpacked here": "aqui só dá para descompactar arquivos .zip, .rar e .7z", "the archive is empty, so nothing was unpacked and it stays where it is": "o arquivo compactado está vazio, então nada foi descompactado e ele fica onde está", "the archive is too large": "o arquivo compactado é grande demais", "only .Sims2Pack files can be installed here": "aqui só dá para instalar arquivos .Sims2Pack", "the Sims2Pack Clean Installer only runs on Windows": "o Sims2Pack Clean Installer só funciona no Windows", "I could not find the Sims2Pack Clean Installer. Set its folder under \"Not installed yet\"": "Não encontrei o Sims2Pack Clean Installer. Indique a pasta dele em \"Ainda não instalados\"", "Windows asked for permission to open the Clean Installer and the answer was No, so nothing was installed": "O Windows pediu permissão para abrir o Clean Installer e a resposta foi Não, então nada foi instalado", "the Clean Installer needs administrator permission and I could not open it that way. Try running Grim Sweeper itself as administrator (right click, Run as administrator)": "o Clean Installer precisa de permissão de administrador e não consegui abri-lo assim. Tente executar o próprio Grim Sweeper como administrador (clique direito, Executar como administrador)", "the pack is no longer there": "o pack não está mais lá", "the Clean Installer stayed open for more than 30 minutes, so I stopped waiting. Nothing was moved": "o Clean Installer ficou aberto por mais de 30 minutos, então parei de esperar. Nada foi movido", "a Clean Installer window is already open. Finish with that one first": "já tem uma janela do Clean Installer aberta. Termine com ela primeiro", "not a package file (missing DBPF signature)": "não é um arquivo package (falta a assinatura DBPF)", "file is cut short (index points past the end of the file)": "o arquivo está incompleto (o índice aponta para além do fim do arquivo)", "file is empty (0 bytes)": "o arquivo está vazio (0 bytes)", "Close Grim Sweeper": "Fechar o Grim Sweeper", "Grim Sweeper is closed. You can close this tab now.": "O Grim Sweeper está fechado. Já pode fechar esta aba."}, "fr": {"a Downloads checker for The Sims 2": "un vérificateur du dossier Downloads des Sims 2", "Sul sul! Here is what I found in your Downloads.": "Sul sul ! Voici ce que j'ai trouvé dans votre dossier Downloads.", "package files": "fichiers package", "total size": "taille totale", "folders": "dossiers", "resources inside them": "ressources à l'intérieur", "things worth a look": "choses à regarder", "Language": "Langue", "Choose where to start:": "Choisissez par où commencer :", "Broken or unreadable files": "Fichiers endommagés ou illisibles", "Files cut short": "Fichiers incomplets", "Empty packages": "Packages vides", "Files made for another game": "Fichiers faits pour un autre jeu", "Not installed yet": "Pas encore installés", "Switched off or misnamed": "Désactivés ou mal nommés", "Buried too deep or path too long": "Trop profonds ou chemin trop long", "Tidy up": "Rangement", "Mod conflicts": "Conflits entre mods", "Same ID, same file name": "Même ID, même nom de fichier", "Same ID, similar file names": "Même ID, noms de fichier proches", "Same ID, different file names": "Même ID, noms de fichier différents", "Content replaced by another file": "Contenu remplacé par un autre fichier", "Identical files": "Fichiers identiques", "Same file name, different content": "Même nom, contenu différent", "Shared pieces that are identical": "Éléments partagés identiques", "Files nobody is looking after: broken, unread or left behind.": "Des fichiers dont personne ne s'occupe : endommagés, non lus ou laissés de côté.", "Mods and content that cannot behave together. She has noticed.": "Des mods et contenus qui ne savent pas se tenir ensemble. Elle l'a remarqué.", "Time to say goodbye to the extra copies.": "Il est temps de dire au revoir aux copies en trop.", "He takes a mod away for testing. Unlike the real one, he brings it back.": "Il emporte un mod pour des tests. Contrairement au vrai, il le rapporte.", "Something is on fire in your game? Describe it and take the problem to an AI chat.": "Quelque chose brûle dans votre jeu ? Décrivez-le et apportez le problème à un chat d'IA.", "Filter by file or folder name...": "Filtrer par nom de fichier ou de dossier...", "Hide reviewed": "Masquer les vérifiés", "Clear all checks": "Effacer toutes les coches", "Collapse all": "Tout replier", "Expand all": "Tout déplier", "Your browser is not saving checks for this file, they will reset when you close it.": "Votre navigateur n'enregistre pas les coches de ce fichier, elles seront effacées à la fermeture.", "Reviewed": "Vérifié", "all reviewed": "tout vérifié", "Clear every Reviewed check in this report?": "Effacer toutes les coches Vérifié de ce rapport ?", "Click to collapse or expand": "Cliquez pour replier ou déplier", "What to do:": "Que faire :", "Nothing found. All clear here.": "Rien trouvé. Tout va bien ici.", "loads last, likely wins": "chargé en dernier, gagne probablement", "identical": "identique", "different": "différent", "These are not valid package files. The game cannot use them, and a broken file can slow loading or cause crashes.": "Ce ne sont pas des fichiers package valides. Le jeu ne peut pas les utiliser, et un fichier endommagé peut ralentir le chargement ou provoquer des plantages.", "remove them and download a fresh copy.": "supprimez-les et téléchargez une nouvelle copie.", "Part of the file is missing, usually from an interrupted download or a bad unzip.": "Une partie du fichier manque, généralement à cause d'un téléchargement interrompu ou d'une mauvaise décompression.", "download these again.": "téléchargez-les à nouveau.", "These look like normal package files, but there is nothing inside them. The game opens them, finds nothing to use, and carries on without a word, so whatever you installed them for (a default replacement, an object, a mod) never shows up. This usually means a download failed, an archive did not unzip properly, or the file was saved while empty.": "Ils ressemblent à des fichiers package normaux, mais ils sont vides. Le jeu les ouvre, n'y trouve rien et continue sans rien dire, donc ce pour quoi vous les avez installés (un remplacement par défaut, un objet, un mod) n'apparaît jamais. En général, un téléchargement a échoué, une archive a été mal décompressée ou le fichier a été enregistré vide.", "download these again from the creator's page. Objects and replacements are usually tens of KB or more, so a new copy of only a few hundred bytes is empty too. In that case unzip the download first or try another browser.": "téléchargez-les à nouveau depuis la page du créateur. Les objets et remplacements font en général des dizaines de Ko ou plus, donc une nouvelle copie de quelques centaines d'octets est vide elle aussi. Dans ce cas, décompressez d'abord le téléchargement ou essayez un autre navigateur.", "download these again from the creator's page. Objects and replacements are usually tens of KB or more, so a new copy of only a few hundred bytes is empty too. In that case unzip the download first or try another browser. The Move buttons put the empty files in": "téléchargez-les à nouveau depuis la page du créateur. Les objets et remplacements font en général des dizaines de Ko ou plus, donc une nouvelle copie de quelques centaines d'octets est vide elle aussi. Dans ce cas, décompressez d'abord le téléchargement ou essayez un autre navigateur. Les boutons de déplacement mettent les fichiers vides dans", ", in the same folders they had in Downloads, and you can put them back at any time.": ", dans les mêmes dossiers que dans Downloads, et vous pouvez les remettre à tout moment.", "Sims 3 and Sims 4 also use .package files, but The Sims 2 cannot read them.": "Les Sims 3 et Les Sims 4 utilisent aussi des fichiers .package, mais Les Sims 2 ne peuvent pas les lire.", "move these out of your Sims 2 Downloads folder.": "sortez-les de votre dossier Downloads des Sims 2.", "Zip, rar, 7z and Sims2Pack files do nothing while they sit in Downloads.": "Les fichiers zip, rar, 7z et Sims2Pack ne font rien tant qu'ils restent dans Downloads.", "unzip them, or install Sims2Pack files with the Clean Installer, then remove the archive.": "décompressez-les, ou installez les Sims2Pack avec le Clean Installer, puis supprimez l'archive.", "unzip them, or install Sims2Pack files with the Clean Installer, then remove the archive. The Unzip buttons unpack an archive right where it is, never replace a file you already have, and then move the archive to": "décompressez-les, ou installez les Sims2Pack avec le Clean Installer, puis supprimez l'archive. Les boutons de décompression ouvrent l'archive là où elle se trouve, ne remplacent jamais un fichier que vous avez déjà, puis déplacent l'archive vers", ", in a folder named like the one it came from. For Sims2Pack files, \"Install with Clean Installer\" opens the pack in the Sims2Pack Clean Installer: click Install there once, then close its window. Grim Sweeper then moves the new package files next to where the pack was and puts the pack in": ", dans un dossier portant le même nom que celui d'origine. Pour les fichiers Sims2Pack, « Installer avec Clean Installer » ouvre le pack dans le Sims2Pack Clean Installer : cliquez une seule fois sur Install, puis fermez sa fenêtre. Grim Sweeper déplace ensuite les nouveaux fichiers package à côté de l'emplacement du pack et range le pack dans", "Files with a doubled or changed ending, such as .package.package or .package.off. Files that do not end in .package are not loaded.": "Fichiers dont l'extension est doublée ou modifiée, comme .package.package ou .package.off. Les fichiers qui ne finissent pas par .package ne sont pas chargés.", "Files five or more folders down may not be read by the game, and very long paths can fail on Windows.": "Le jeu peut ne pas lire les fichiers situés à cinq dossiers de profondeur ou plus, et les chemins très longs peuvent échouer sous Windows.", "move them closer to the top of Downloads.": "déplacez-les plus près du haut de Downloads.", "Harmless leftovers: system junk files and empty folders.": "Restes inoffensifs : fichiers parasites du système et dossiers vides.", "Two or more files change the same piece of game behaviour, and their versions are different. Only one can be used, so part of the other mod will silently stop working.": "Deux fichiers ou plus modifient le même comportement du jeu, et leurs versions sont différentes. Un seul peut être utilisé, donc une partie de l'autre mod cessera de fonctionner sans prévenir.", "check whether the files are two versions of the same mod (keep the newer one) or two different mods (check the creators' notes for compatibility). Some mods are designed to override another on purpose, so not every entry here is a problem.": "vérifiez si les fichiers sont deux versions du même mod (gardez la plus récente) ou deux mods différents (consultez les notes des créateurs sur la compatibilité). Certains mods sont faits pour en remplacer un autre volontairement, donc tout ici n'est pas un problème.", "Packages with exactly the same file name, sitting in different folders, that carry the same object ID. Almost always one download installed twice, or an old and a new version of it. Only one can show up in the game.": "Des packages portant exactement le même nom, dans des dossiers différents, avec le même ID d'objet. Presque toujours un même téléchargement installé deux fois, ou une ancienne et une nouvelle version. Un seul peut apparaître dans le jeu.", "keep one copy, the newest if they differ.": "gardez une copie, la plus récente si elles diffèrent.", "Looking for a file you have twice under the same name? When the two copies are exactly alike they are listed in": "Vous cherchez un fichier que vous avez en double sous le même nom ? Quand les deux copies sont exactement identiques, elles sont listées dans", "or in": "ou dans", "Packages with related names that carry the same object ID, such as a mod and its v2, a fix, a copy or an alternate version. Only one can show up in the game.": "Des packages aux noms proches avec le même ID d'objet, comme un mod et sa v2, un correctif, une copie ou une version alternative. Un seul peut apparaître dans le jeu.", "they are probably versions of one thing. Keep the one you want.": "ce sont probablement des versions d'une même chose. Gardez celle que vous voulez.", "Packages whose names have nothing in common but carry the same object ID. These are most likely different objects fighting over one ID: only one shows up in the catalogue, or objects swap places in your lots.": "Des packages aux noms sans rapport, mais avec le même ID d'objet. Ce sont très probablement des objets différents qui se disputent un ID : un seul apparaît dans le catalogue, ou des objets changent de place sur vos terrains.", "decide which object you want and take the other out.": "décidez quel objet vous voulez et retirez l'autre.", "Two or more files carry the same mesh, texture or other content piece with different contents. The game uses only one of them. This is normal for a fix or an edited version, and a problem when it is an accident.": "Deux fichiers ou plus contiennent le même maillage, la même texture ou un autre élément, mais avec un contenu différent. Le jeu n'en utilise qu'un. C'est normal pour un correctif ou une version modifiée, et un problème quand c'est accidentel.", "if one file is a fixed or newer version of the other, you can usually remove the older one.": "si un fichier est la version corrigée ou plus récente de l'autre, vous pouvez en général supprimer l'ancien.", "keep one copy from each group.": "gardez une copie de chaque groupe.", "keep one copy from each group. \"Keep one of each\" leaves the copy in the last folder and takes the others out for testing.": "gardez une copie de chaque groupe. « Garder un de chaque » laisse la copie du dernier dossier et retire les autres pour test.", "Files with the same name in different folders that are not the same inside. Often an old and a new version of one download.": "Des fichiers du même nom dans des dossiers différents qui ne sont pas identiques à l'intérieur. Souvent une ancienne et une nouvelle version d'un même téléchargement.", "compare dates and sizes, and keep the version you want.": "comparez les dates et les tailles, et gardez la version que vous voulez.", "Different files that include the very same piece, for example a mesh bundled into more than one download. This is harmless. It is listed so you know the files overlap.": "Des fichiers différents qui contiennent exactement le même élément, par exemple un maillage inclus dans plusieurs téléchargements. C'est sans danger. C'est listé pour que vous sachiez que ces fichiers se chevauchent.", "Does this conflict with... Paste the name of a mod to see if another file edits the same thing.": "Est-ce que ça entre en conflit avec... ? Collez le nom d'un mod pour voir si un autre fichier modifie la même chose.", "Paste a file name, for example: Sim Blender.package": "Collez un nom de fichier, par exemple : Sim Blender.package", "Check for conflicts": "Chercher des conflits", "How it works": "Comment ça marche", "Paste or type the name of a file from your Downloads. The whole name or just a part of it works, with or without \".package\" at the end. If several files match, pick the one you mean from the list.": "Collez ou tapez le nom d'un fichier de votre Downloads. Le nom complet ou une partie suffit, avec ou sans « .package » à la fin. Si plusieurs fichiers correspondent, choisissez le bon dans la liste.", "I then show every other file in your Downloads that carries the same piece of the game: the same behaviour, object ID, mesh or texture. For each one you see whether the two versions are different (a real conflict) or identical (harmless), which file loads last and probably wins, and the names of the shared pieces when they have one.": "Je montre ensuite tous les autres fichiers de votre Downloads qui contiennent le même élément du jeu : même comportement, même ID d'objet, même maillage ou même texture. Pour chacun, vous voyez si les deux versions sont différentes (un vrai conflit) ou identiques (sans danger), quel fichier est chargé en dernier et gagne probablement, et le nom des éléments partagés quand ils en ont un.", "I only compare files that were inside Downloads during this scan. Mods you took out for testing and the game's own files are not included, so use \"Scan again\" after moving things.": "Je ne compare que les fichiers présents dans Downloads pendant cette analyse. Les mods retirés pour test et les fichiers du jeu lui-même ne sont pas inclus, alors utilisez « Analyser à nouveau » après avoir déplacé des fichiers.", "Mod conflict": "Conflit entre mods", "Another file changes the same game behaviour and the versions are different. Only one can work.": "Un autre fichier modifie le même comportement du jeu et les versions sont différentes. Un seul peut fonctionner.", "Same object ID": "Même ID d'objet", "These files use the same object ID. Only one of them can show up in the game.": "Ces fichiers utilisent le même ID d'objet. Un seul d'entre eux peut apparaître dans le jeu.", "Content replaced": "Contenu remplacé", "Another file carries the same mesh or texture with different contents. Only one is used.": "Un autre fichier contient le même maillage ou la même texture avec un contenu différent. Un seul est utilisé.", "Same name, different content": "Même nom, contenu différent", "Another file has this name with different content. One may be an old version.": "Un autre fichier porte ce nom avec un contenu différent. L'un est peut-être une ancienne version.", "Exact copy": "Copie exacte", "An exact copy of this file. Harmless, but one can go.": "Une copie exacte de ce fichier. Sans danger, mais l'une peut partir.", "Identical shared pieces": "Éléments partagés identiques", "These files include the very same pieces. Harmless.": "Ces fichiers contiennent exactement les mêmes éléments. Sans danger.", "The files have exactly the same name.": "Les fichiers ont exactement le même nom.", "The files have similar names, so they are probably versions of one download.": "Les fichiers ont des noms proches, ce sont donc probablement des versions d'un même téléchargement.", "The files have different names, so they are probably different objects.": "Les fichiers ont des noms différents, ce sont donc probablement des objets différents.", "No conflict found.": "Aucun conflit trouvé.", "No other file in your Downloads edits the same thing as this one.": "Aucun autre fichier de votre Downloads ne modifie la même chose que celui-ci.", "Yes.": "Oui.", "No real conflict.": "Aucun vrai conflit.", "Only harmless overlaps found.": "Seulement des chevauchements sans danger.", "Shared with:": "Partagé avec :", "Loads last and probably wins:": "Chargé en dernier et gagne probablement :", "This file loads last, so it probably wins.": "Ce fichier est chargé en dernier, il gagne donc probablement.", "Show in the report": "Voir dans le rapport", "No package file in your Downloads has": "Aucun fichier package de votre Downloads ne contient", "in its name. Try a shorter part of the name.": "dans son nom. Essayez une partie plus courte du nom.", "Paste or type a file name first.": "Collez ou tapez d'abord un nom de fichier.", "Describe the problem and I will write a ready message for an AI chat, with what this scan found about it.": "Décrivez le problème et j'écris un message prêt pour un chat d'IA, avec ce que cette analyse a trouvé à ce sujet.", "Example: I installed a replacement for the police car but it does not change": "Exemple : j'ai installé un remplacement pour la voiture de police mais elle ne change pas", "Make a prompt for an AI chat": "Créer un prompt pour un chat d'IA", "Your prompt is ready": "Votre prompt est prêt", "Fill in the blanks under \"Details only I know\" (you can type right in the box), then copy it and paste it into an AI chat. A screenshot of the problem helps a lot too. It shows file and folder names from inside Downloads only, never your user name or full paths.": "Remplissez les blancs sous « Détails que je suis seul à connaître » (vous pouvez écrire directement dans le cadre), puis copiez-le et collez-le dans un chat d'IA. Une capture d'écran du problème aide beaucoup aussi. Il ne montre que des noms de fichiers et de dossiers à l'intérieur de Downloads, jamais votre nom d'utilisateur ni des chemins complets.", "Copy prompt": "Copier le prompt", "Our suggestion:": "Notre suggestion :", "paste the prompt into Claude and pick the Fable model. Any AI chat can work, and none of them is always right, so treat the answer as advice: test a change by moving a file out of Downloads, never by deleting it.": "collez le prompt dans Claude et choisissez le modèle Fable. N'importe quel chat d'IA peut convenir, et aucun n'a toujours raison, alors prenez la réponse comme un conseil : testez un changement en sortant un fichier de Downloads, jamais en le supprimant.", "Write what is going wrong in your own words and mention the item or the creator. I pick out the important words and look for files, folders and objects in your Downloads with those names.": "Décrivez avec vos mots ce qui ne va pas et mentionnez l'objet ou le créateur. Je repère les mots importants et cherche des fichiers, dossiers et objets de votre Downloads portant ces noms.", "Then I write a message you can paste into an AI chat. It holds your problem, what this scan found for the matching files, and the facts about each one: size, which game it is for, the objects inside with their IDs, and the model they use. It also has a few blanks for things only you know, like when the problem happens and what you installed.": "J'écris ensuite un message à coller dans un chat d'IA. Il contient votre problème, ce que cette analyse a trouvé pour les fichiers correspondants, et les détails de chacun : taille, jeu concerné, objets à l'intérieur avec leurs ID et modèle utilisé. Il a aussi quelques blancs pour ce que vous seul savez, comme quand le problème survient et ce que vous avez installé.", "I work offline by matching words, so if the prompt lists no matching files, try the creator's name or part of the real file name and press the button again.": "Je travaille hors ligne en comparant des mots : si le prompt ne liste aucun fichier correspondant, essayez le nom du créateur ou une partie du vrai nom du fichier et cliquez à nouveau sur le bouton.", "Describe the problem first.": "Décrivez d'abord le problème.", "I could not pick out the name of an item or creator. Add a word or two that would be in the file name.": "Je n'ai pas pu repérer le nom d'un objet ou d'un créateur. Ajoutez un ou deux mots qui seraient dans le nom du fichier.", "No matching file found": "Aucun fichier correspondant trouvé", "Nothing in your Downloads folder has these words in a file, folder or object name:": "Rien dans votre Downloads n'a ces mots dans un nom de fichier, de dossier ou d'objet :", "The download may not be in this Downloads folder at all, or may be named very differently. Try the creator's name or part of the real file name.": "Le téléchargement n'est peut-être pas du tout dans ce dossier Downloads, ou porte un nom très différent. Essayez le nom du créateur ou une partie du vrai nom du fichier.", "If you installed it as a zip or Sims2Pack, check the section \"Not installed yet\".": "Si vous l'avez installé en zip ou en Sims2Pack, regardez la section « Pas encore installés ».", "Probable causes": "Causes probables", "The scan found": "L'analyse", "nothing wrong": "n'a rien trouvé d'anormal", "Loads over it:": "Chargé par-dessus :", "Other file:": "Autre fichier :", "Other files:": "Autres fichiers :", "no findings": "aucun constat", "Also worth checking": "À vérifier aussi", "Copied. Paste it into your AI chat. We suggest Claude with the Fable model.": "Copié. Collez-le dans votre chat d'IA. Nous suggérons Claude avec le modèle Fable.", "Copied. Paste it into your AI chat.": "Copié. Collez-le dans votre chat d'IA.", "Press Ctrl+C to copy the selected text.": "Appuyez sur Ctrl+C pour copier le texte sélectionné.", "This file is cut short, so the game may load only part of it.": "Ce fichier est incomplet, le jeu n'en charge donc peut-être qu'une partie.", "This file is empty inside, so the game loads nothing from it. Download it again.": "Ce fichier est vide à l'intérieur, le jeu n'en charge donc rien. Téléchargez-le à nouveau.", "This file was made for another Sims game. The Sims 2 ignores it.": "Ce fichier a été fait pour un autre jeu Sims. Les Sims 2 l'ignorent.", "This is still an archive. The game never loaded what is inside it.": "C'est encore une archive. Le jeu n'a jamais chargé ce qu'elle contient.", "The name does not end in .package, so the game skips this file.": "Le nom ne finit pas par .package, le jeu ignore donc ce fichier.", "The path to this file is very long and may fail to load.": "Le chemin de ce fichier est très long et risque de ne pas se charger.", "This file sits five or more folders deep and may not be read.": "Ce fichier se trouve à cinq dossiers de profondeur ou plus et risque de ne pas être lu.", "It shares an object ID with another file. Only one of them can show up in the game.": "Il partage un ID d'objet avec un autre fichier. Un seul des deux peut apparaître dans le jeu.", "Another file has the same name with different content. You may be running an old version.": "Un autre fichier porte le même nom avec un contenu différent. Vous utilisez peut-être une ancienne version.", "There is an exact copy of this file. Harmless, but one can go.": "Il existe une copie exacte de ce fichier. Sans danger, mais l'une peut partir.", "It shares identical pieces with another file. Harmless.": "Il partage des éléments identiques avec un autre fichier. Sans danger.", "Another file changes the same game behaviour and loads later, so it probably wins. This file may be doing nothing.": "Un autre fichier modifie le même comportement du jeu et est chargé après, il gagne donc probablement. Ce fichier ne sert peut-être à rien.", "Another file carries the same mesh or texture and loads later, so it probably wins. This file may be doing nothing.": "Un autre fichier contient le même maillage ou la même texture et est chargé après, il gagne donc probablement. Ce fichier ne sert peut-être à rien.", "This file loads last and overrides part of another file. If what you expected comes from the other file, this one is blocking it.": "Ce fichier est chargé en dernier et remplace une partie d'un autre fichier. Si ce que vous attendiez vient de l'autre fichier, celui-ci le bloque.", "A replacement only works when nothing else replaces the same thing. Look for a second replacement under a different name or from another creator.": "Un remplacement ne fonctionne que si rien d'autre ne remplace la même chose. Cherchez un deuxième remplacement sous un autre nom ou d'un autre créateur.", "Delete the game cache files (Groups.cache and Accessory.cache in your Sims 2 documents folder), then restart the game.": "Supprimez les fichiers de cache du jeu (Groups.cache et Accessory.cache dans votre dossier de documents des Sims 2), puis relancez le jeu.", "Check the download page: it may need an expansion pack, or it may replace only one version of the item.": "Vérifiez la page de téléchargement : il faut peut-être une extension, ou il ne remplace qu'une version de l'objet.", "Make sure custom content is turned on in the game options.": "Vérifiez que le contenu personnalisé est activé dans les options du jeu.", "Blue flashing or invisible items usually mean a missing mesh or texture. Download the mesh again from the creator's page. A missing piece check is planned for a later version of Grim Sweeper.": "Des objets qui clignotent en bleu ou sont invisibles signifient généralement qu'il manque un maillage ou une texture. Téléchargez à nouveau le maillage depuis la page du créateur. Une vérification des éléments manquants est prévue dans une future version de Grim Sweeper.", "Take out your newest downloads first. If the crash stops, add them back half at a time until it returns.": "Retirez d'abord vos téléchargements les plus récents. Si le plantage s'arrête, remettez-les par moitiés jusqu'à ce qu'il revienne.", "Delete the game cache files (Groups.cache and Accessory.cache), then restart.": "Supprimez les fichiers de cache du jeu (Groups.cache et Accessory.cache), puis relancez.", "Items that vanish or swap places usually share an object ID with another download. See the \"Same ID\" sections.": "Les objets qui disparaissent ou changent de place partagent généralement un ID d'objet avec un autre téléchargement. Voir les sections « Même ID ».", "A recolour only shows up when its mesh is also installed.": "Un recolor n'apparaît que si son maillage est aussi installé.", "Two mods that change the same behaviour cannot both work. See the section \"Mod conflicts\".": "Deux mods qui modifient le même comportement ne peuvent pas fonctionner ensemble. Voir la section « Conflits entre mods ».", "Check that the mod matches your game version and expansion packs.": "Vérifiez que le mod correspond à votre version du jeu et à vos extensions.", "Broken files and exact copies make loading slower. Clear the red and amber sections first.": "Les fichiers endommagés et les copies exactes ralentissent le chargement. Videz d'abord les sections rouges et roses.", "Take out half of your downloads and test. Repeat with the half that still has the problem until you find the file.": "Retirez la moitié de vos téléchargements et testez. Recommencez avec la moitié qui a encore le problème jusqu'à trouver le fichier.", "I play The Sims 2 on PC with custom content and mods. I scanned my Downloads folder with a tool called Grim Sweeper, and I need help finding the cause of a problem.": "Je joue aux Sims 2 sur PC avec du contenu personnalisé et des mods. J'ai analysé mon dossier Downloads avec un outil appelé Grim Sweeper, et j'ai besoin d'aide pour trouver la cause d'un problème.", "MY PROBLEM": "MON PROBLÈME", "DETAILS ONLY I KNOW (I filled these in before sending)": "DÉTAILS QUE JE SUIS SEUL À CONNAÎTRE (remplis avant d'envoyer)", "- Game edition (Ultimate Collection, Legacy Collection, discs, or Mac Super Collection):": "- Édition du jeu (Ultimate Collection, Legacy Collection, disques ou Mac Super Collection) :", "- When it happens (what my Sim is doing, which NPC, vehicle or event shows up):": "- Quand ça arrive (ce que fait mon Sim, quel PNJ, véhicule ou événement apparaît) :", "- What I installed for this (file name, creator, and download link if I have it):": "- Ce que j'ai installé pour ça (nom du fichier, créateur et lien de téléchargement si je l'ai) :", "- What I already tried:": "- Ce que j'ai déjà essayé :", "- Did I fully close and restart the game after installing (yes / no):": "- Ai-je complètement fermé et relancé le jeu après l'installation (oui / non) :", "- Was the problem already happening when I last saved (for example a car or NPC already on its way or parked):": "- Le problème était-il déjà en cours à ma dernière sauvegarde (par exemple une voiture ou un PNJ déjà en route ou garé) :", "- I can send a screenshot of the problem: yes / no": "- Je peux envoyer une capture d'écran du problème : oui / non", "WHAT THE SCAN FOUND FOR THE FILES THAT MATCH MY DESCRIPTION": "CE QUE L'ANALYSE A TROUVÉ POUR LES FICHIERS QUI CORRESPONDENT À MA DESCRIPTION", "Scan found no problems with the matching files.": "L'analyse n'a trouvé aucun problème dans les fichiers correspondants.", "The tool could not pick out an item or creator name from my description, so it matched no files.": "L'outil n'a pas pu repérer un nom d'objet ou de créateur dans ma description, il n'a donc trouvé aucun fichier.", "FILES THAT MATCH MY DESCRIPTION (paths are inside my Downloads folder, with file size, number of items inside, which game the file is for, the objects inside with their IDs, and the model each object uses)": "FICHIERS QUI CORRESPONDENT À MA DESCRIPTION (les chemins sont à l'intérieur de mon dossier Downloads, avec la taille du fichier, le nombre d'éléments, le jeu concerné, les objets à l'intérieur avec leurs ID et le modèle utilisé par chaque objet)", "made for another game, not The Sims 2": "fait pour un autre jeu, pas pour Les Sims 2", "not a readable package file": "pas un fichier package lisible", "not a .package file, the game skips it": "pas un fichier .package, le jeu l'ignore", "Sims 2 package, but empty": "package des Sims 2, mais vide", "Sims 2 package": "package des Sims 2", "MY DOWNLOADS FOLDER AT A GLANCE": "MON DOSSIER DOWNLOADS EN BREF", "WHAT THE SCAN CANNOT SEE": "CE QUE L'ANALYSE NE PEUT PAS VOIR", "Missing meshes or textures, which expansion packs I have, my game version, the game's own files, and anything outside the Downloads folder. It also cannot tell which object in the game I am looking at. \"Loads last\" in the findings is the tool's best guess from alphabetical order.": "Les maillages ou textures manquants, les extensions que j'ai, ma version du jeu, les fichiers du jeu lui-même et tout ce qui est hors du dossier Downloads. Elle ne peut pas non plus savoir quel objet du jeu je regarde. « Chargé en dernier » dans les constats est la meilleure supposition de l'outil d'après l'ordre alphabétique.", "COMMON CAUSES WORTH CHECKING": "CAUSES FRÉQUENTES À VÉRIFIER", "- A download made for another game. The Sims 3 and The Sims 4 also use .package files, and some creators make the same item for several games.": "- Un téléchargement fait pour un autre jeu. Les Sims 3 et Les Sims 4 utilisent aussi des fichiers .package, et certains créateurs font le même objet pour plusieurs jeux.", "- A file far too small for what it should hold. Objects and replacements are usually tens of KB or more, so a file of a few hundred bytes is probably empty or a failed download.": "- Un fichier bien trop petit pour ce qu'il devrait contenir. Les objets et remplacements font en général des dizaines de Ko ou plus, donc un fichier de quelques centaines d'octets est probablement vide ou un téléchargement raté.", "- A replacement made for a different object than the one I see. The game often has several objects that share one look. For example, the Law Enforcement carpool, the police who answer calls, and the Pets animal control officer all drive the same police car, and a default replacement only changes the one it was made for.": "- Un remplacement fait pour un autre objet que celui que je vois. Le jeu a souvent plusieurs objets qui partagent la même apparence. Par exemple, la voiture de covoiturage de la carrière Police, la police qui répond aux appels et l'agent de contrôle des animaux d'Animaux & Cie conduisent la même voiture de police, et un remplacement par défaut ne change que celui pour lequel il a été fait.", "- Another file that replaces the same thing and loads later. Files that share an object ID replace each other.": "- Un autre fichier qui remplace la même chose et est chargé après. Les fichiers qui partagent un ID d'objet se remplacent entre eux.", "- A change made while the game was running, or an NPC or car that was already on its way when the game was saved. The game needs a full restart to pick up new downloads.": "- Un changement fait pendant que le jeu tournait, ou un PNJ ou une voiture déjà en route au moment de la sauvegarde. Le jeu doit être complètement relancé pour prendre en compte les nouveaux téléchargements.", "HOW I WOULD LIKE YOU TO HELP": "COMMENT J'AIMERAIS QUE VOUS M'AIDIEZ", "1. List the most probable causes, most likely first, and say why.": "1. Listez les causes les plus probables, la plus probable en premier, et expliquez pourquoi.", "2. Give me step by step checks I can do, in plain language.": "2. Donnez-moi des vérifications étape par étape que je peux faire, en langage simple.", "3. If any details above are missing or you need more information, ask me up to three short questions first.": "3. S'il manque des détails ci-dessus ou s'il vous faut plus d'informations, posez-moi d'abord jusqu'à trois questions courtes.", "4. If a screenshot would help, ask me for one.": "4. Si une capture d'écran peut aider, demandez-m'en une.", "5. Do not tell me to delete files. Suggest moving a file out of Downloads to test, so I can put it back.": "5. Ne me dites pas de supprimer des fichiers. Proposez de sortir un fichier de Downloads pour tester, pour que je puisse le remettre.", "Mods you take out for testing go to:": "Les mods retirés pour test vont dans :", "Browse...": "Parcourir...", "Use the default folder": "Utiliser le dossier par défaut", "Paste a path": "Coller un chemin", "Scan again": "Analyser à nouveau", "Scanning...": "Analyse en cours...", "Paste a folder path, for example D:\\Sims Stuff": "Collez le chemin d'un dossier, par exemple D:\\Trucs Sims", "Use this folder": "Utiliser ce dossier", "Waiting in your test folder:": "En attente dans votre dossier de test :", "These files are out of the game for now. Put one back to return it to its original folder in Downloads.": "Ces fichiers sont hors du jeu pour l'instant. Remettez-en un pour le renvoyer dans son dossier d'origine dans Downloads.", "The \"Take out for testing\" buttons appear when you open the report by running Grim Sweeper, and work while its window stays open.": "Les boutons « Retirer pour test » apparaissent quand vous ouvrez le rapport en lançant Grim Sweeper, et fonctionnent tant que sa fenêtre reste ouverte.", "Grim Sweeper is closed. Run it again to move files.": "Grim Sweeper est fermé. Relancez-le pour déplacer des fichiers.", "Take out for testing": "Retirer pour test", "Put back in Downloads": "Remettre dans Downloads", "Out for testing": "Retiré pour test", "Something went wrong.": "Une erreur s'est produite.", "Back to the default folder.": "Retour au dossier par défaut.", "A folder window is opening. It may appear behind this browser window.": "Une fenêtre de choix de dossier s'ouvre. Elle peut apparaître derrière cette fenêtre du navigateur.", "No folder picked, nothing changed.": "Aucun dossier choisi, rien n'a changé.", "Paste a folder path first.": "Collez d'abord le chemin d'un dossier.", "Nothing left to take out here.": "Plus rien à retirer ici.", "Nothing here is out for testing.": "Rien ici n'est retiré pour test.", "Take out all in this section": "Tout retirer dans cette section", "Take out all in this group": "Tout retirer dans ce groupe", "Put all back": "Tout remettre", "Keep one of each, take out the rest": "Garder un de chaque, retirer le reste", "Keep the last one, take out the rest": "Garder le dernier, retirer le reste", "Nothing to do: every group here already has just one copy in Downloads.": "Rien à faire : chaque groupe ici n'a déjà plus qu'une copie dans Downloads.", "Nothing to do: every ID here already has just one file in Downloads.": "Rien à faire : chaque ID ici n'a déjà plus qu'un fichier dans Downloads.", "last folder": "dernier dossier", "Move out": "Retirer", "Put back": "Remettre", "Moved out": "Retiré", "All moved out": "Tout est retiré", "Unzipped": "Décompressé", "Unzipping...": "Décompression...", "Unzip here": "Décompresser ici", "All unzipped": "Tout est décompressé", "Done. Press \"Scan again\" to check the new files.": "C'est fait. Cliquez sur « Analyser à nouveau » pour vérifier les nouveaux fichiers.", "Install with Clean Installer": "Installer avec Clean Installer", "Put away": "Rangé", "Installed": "Installé", "Waiting for the Clean Installer window...": "En attente de la fenêtre du Clean Installer...", "If Windows asks for permission to open the Clean Installer, choose Yes.": "Si Windows demande l'autorisation d'ouvrir le Clean Installer, choisissez Oui.", "The Clean Installer closed right away and nothing new appeared.": "Le Clean Installer s'est fermé tout de suite et rien de nouveau n'est apparu.", "Nothing new appeared in Downloads, Teleport, LotCatalog or SavedSims, so the pack stays here.": "Rien de nouveau n'est apparu dans Downloads, Teleport, LotCatalog ou SavedSims, le pack reste donc ici.", "If you did install it, use \"Put the pack away\".": "Si vous l'avez bien installé, utilisez « Ranger le pack ».", "Put the pack away": "Ranger le pack", "Sims2Pack Clean Installer:": "Sims2Pack Clean Installer :", "Not found": "Introuvable", "Change folder": "Changer de dossier", "Paste the Clean Installer folder, for example D:\\Sims 2 Clean Installer": "Collez le dossier du Clean Installer, par exemple D:\\Sims 2 Clean Installer", "wrong host": "mauvais hôte", "this report is out of date, close it and run Grim Sweeper again": "ce rapport n'est plus à jour, fermez-le et relancez Grim Sweeper", "wrong method": "mauvaise méthode", "bad request": "requête invalide", "empty path": "chemin vide", "not a relative path": "pas un chemin relatif", "not a path inside the folder": "pas un chemin à l'intérieur du dossier", "only .package files can be moved": "seuls les fichiers .package peuvent être déplacés", "the file is no longer there": "le fichier n'est plus là", "that is not a normal file": "ce n'est pas un fichier normal", "a file with this name is already in the other folder, nothing was moved": "un fichier de ce nom existe déjà dans l'autre dossier, rien n'a été déplacé", "a file with this name is already in Grimsweeper_empty, nothing was moved": "un fichier de ce nom existe déjà dans Grimsweeper_empty, rien n'a été déplacé", "a file with this name is already in Downloads, nothing was moved": "un fichier de ce nom existe déjà dans Downloads, rien n'a été déplacé", "the copy did not match the original": "la copie ne correspondait pas à l'original", "no folder chosen": "aucun dossier choisi", "that is not a full folder path": "ce n'est pas le chemin complet d'un dossier", "that folder does not exist": "ce dossier n'existe pas", "that folder is inside Downloads, so the game would still load the mods. Pick a folder outside Downloads": "ce dossier est dans Downloads, le jeu chargerait donc encore les mods. Choisissez un dossier hors de Downloads", "that folder contains your Downloads folder. Pick a different one": "ce dossier contient votre dossier Downloads. Choisissez-en un autre", "I could not open the folder window here. Paste the folder path below.": "Je n'ai pas pu ouvrir la fenêtre de dossier ici. Collez le chemin du dossier ci-dessous.", "the archive is no longer there": "l'archive n'est plus là", "only .zip, .rar and .7z files can be unpacked here": "seuls les fichiers .zip, .rar et .7z peuvent être décompressés ici", "the archive is empty, so nothing was unpacked and it stays where it is": "l'archive est vide, rien n'a donc été décompressé et elle reste à sa place", "the archive is too large": "l'archive est trop volumineuse", "only .Sims2Pack files can be installed here": "seuls les fichiers .Sims2Pack peuvent être installés ici", "the Sims2Pack Clean Installer only runs on Windows": "le Sims2Pack Clean Installer ne fonctionne que sous Windows", "I could not find the Sims2Pack Clean Installer. Set its folder under \"Not installed yet\"": "Je n'ai pas trouvé le Sims2Pack Clean Installer. Indiquez son dossier dans « Pas encore installés »", "Windows asked for permission to open the Clean Installer and the answer was No, so nothing was installed": "Windows a demandé l'autorisation d'ouvrir le Clean Installer et la réponse a été Non, rien n'a donc été installé", "the Clean Installer needs administrator permission and I could not open it that way. Try running Grim Sweeper itself as administrator (right click, Run as administrator)": "le Clean Installer a besoin des droits d'administrateur et je n'ai pas pu l'ouvrir ainsi. Essayez de lancer Grim Sweeper lui-même en tant qu'administrateur (clic droit, Exécuter en tant qu'administrateur)", "the pack is no longer there": "le pack n'est plus là", "the Clean Installer stayed open for more than 30 minutes, so I stopped waiting. Nothing was moved": "le Clean Installer est resté ouvert plus de 30 minutes, j'ai donc arrêté d'attendre. Rien n'a été déplacé", "a Clean Installer window is already open. Finish with that one first": "une fenêtre du Clean Installer est déjà ouverte. Terminez d'abord avec celle-là", "not a package file (missing DBPF signature)": "pas un fichier package (signature DBPF manquante)", "file is cut short (index points past the end of the file)": "le fichier est incomplet (l'index pointe au-delà de la fin du fichier)", "file is empty (0 bytes)": "le fichier est vide (0 octet)", "Close Grim Sweeper": "Fermer Grim Sweeper", "Grim Sweeper is closed. You can close this tab now.": "Grim Sweeper est fermé. Vous pouvez fermer cet onglet."}, "de": {"a Downloads checker for The Sims 2": "ein Prüfer für den Downloads-Ordner von Die Sims 2", "Sul sul! Here is what I found in your Downloads.": "Sul sul! Das habe ich in deinem Downloads-Ordner gefunden.", "package files": "Package-Dateien", "total size": "Gesamtgröße", "folders": "Ordner", "resources inside them": "Ressourcen darin", "things worth a look": "Dinge zum Anschauen", "Language": "Sprache", "Choose where to start:": "Wähle, wo du anfangen willst:", "Broken or unreadable files": "Beschädigte oder unlesbare Dateien", "Files cut short": "Unvollständige Dateien", "Empty packages": "Leere Packages", "Files made for another game": "Dateien für ein anderes Spiel", "Not installed yet": "Noch nicht installiert", "Switched off or misnamed": "Deaktiviert oder falsch benannt", "Buried too deep or path too long": "Zu tief verschachtelt oder Pfad zu lang", "Tidy up": "Aufräumen", "Mod conflicts": "Mod-Konflikte", "Same ID, same file name": "Gleiche ID, gleicher Dateiname", "Same ID, similar file names": "Gleiche ID, ähnliche Dateinamen", "Same ID, different file names": "Gleiche ID, verschiedene Dateinamen", "Content replaced by another file": "Inhalt durch eine andere Datei ersetzt", "Identical files": "Identische Dateien", "Same file name, different content": "Gleicher Name, anderer Inhalt", "Shared pieces that are identical": "Identische gemeinsame Teile", "Files nobody is looking after: broken, unread or left behind.": "Dateien, um die sich niemand kümmert: beschädigt, ungelesen oder zurückgelassen.", "Mods and content that cannot behave together. She has noticed.": "Mods und Inhalte, die sich nicht vertragen. Sie hat es bemerkt.", "Time to say goodbye to the extra copies.": "Zeit, den überzähligen Kopien Tschüss zu sagen.", "He takes a mod away for testing. Unlike the real one, he brings it back.": "Er nimmt einen Mod zum Testen mit. Anders als der echte bringt er ihn zurück.", "Something is on fire in your game? Describe it and take the problem to an AI chat.": "Brennt etwas in deinem Spiel? Beschreib es und bring das Problem zu einem KI-Chat.", "Filter by file or folder name...": "Nach Datei- oder Ordnernamen filtern...", "Hide reviewed": "Geprüfte ausblenden", "Clear all checks": "Alle Haken entfernen", "Collapse all": "Alle einklappen", "Expand all": "Alle ausklappen", "Your browser is not saving checks for this file, they will reset when you close it.": "Dein Browser speichert die Haken für diese Datei nicht, sie verschwinden beim Schließen.", "Reviewed": "Geprüft", "all reviewed": "alles geprüft", "Clear every Reviewed check in this report?": "Alle Geprüft-Haken in diesem Bericht entfernen?", "Click to collapse or expand": "Klicken zum Ein- oder Ausklappen", "What to do:": "Was tun:", "Nothing found. All clear here.": "Nichts gefunden. Hier ist alles in Ordnung.", "loads last, likely wins": "lädt zuletzt, gewinnt wahrscheinlich", "identical": "identisch", "different": "unterschiedlich", "These are not valid package files. The game cannot use them, and a broken file can slow loading or cause crashes.": "Das sind keine gültigen Package-Dateien. Das Spiel kann sie nicht nutzen, und eine beschädigte Datei kann das Laden verlangsamen oder Abstürze verursachen.", "remove them and download a fresh copy.": "entferne sie und lade eine neue Kopie herunter.", "Part of the file is missing, usually from an interrupted download or a bad unzip.": "Ein Teil der Datei fehlt, meist wegen eines abgebrochenen Downloads oder schlechten Entpackens.", "download these again.": "lade sie erneut herunter.", "These look like normal package files, but there is nothing inside them. The game opens them, finds nothing to use, and carries on without a word, so whatever you installed them for (a default replacement, an object, a mod) never shows up. This usually means a download failed, an archive did not unzip properly, or the file was saved while empty.": "Sie sehen aus wie normale Package-Dateien, aber es ist nichts darin. Das Spiel öffnet sie, findet nichts und macht wortlos weiter, also taucht das, wofür du sie installiert hast (ein Default-Ersatz, ein Objekt, ein Mod), nie auf. Meist ist ein Download fehlgeschlagen, ein Archiv wurde nicht richtig entpackt oder die Datei wurde leer gespeichert.", "download these again from the creator's page. Objects and replacements are usually tens of KB or more, so a new copy of only a few hundred bytes is empty too. In that case unzip the download first or try another browser.": "lade sie erneut von der Seite des Erstellers herunter. Objekte und Ersatzdateien haben meist Dutzende KB oder mehr, also ist eine neue Kopie von nur ein paar hundert Bytes ebenfalls leer. Entpacke dann zuerst den Download oder versuch einen anderen Browser.", "download these again from the creator's page. Objects and replacements are usually tens of KB or more, so a new copy of only a few hundred bytes is empty too. In that case unzip the download first or try another browser. The Move buttons put the empty files in": "lade sie erneut von der Seite des Erstellers herunter. Objekte und Ersatzdateien haben meist Dutzende KB oder mehr, also ist eine neue Kopie von nur ein paar hundert Bytes ebenfalls leer. Entpacke dann zuerst den Download oder versuch einen anderen Browser. Die Verschieben-Knöpfe legen die leeren Dateien in", ", in the same folders they had in Downloads, and you can put them back at any time.": ", in denselben Ordnern wie in Downloads, und du kannst sie jederzeit zurücklegen.", "Sims 3 and Sims 4 also use .package files, but The Sims 2 cannot read them.": "Die Sims 3 und Die Sims 4 nutzen auch .package-Dateien, aber Die Sims 2 kann sie nicht lesen.", "move these out of your Sims 2 Downloads folder.": "nimm sie aus deinem Downloads-Ordner von Die Sims 2 heraus.", "Zip, rar, 7z and Sims2Pack files do nothing while they sit in Downloads.": "Zip-, Rar-, 7z- und Sims2Pack-Dateien bewirken nichts, solange sie in Downloads liegen.", "unzip them, or install Sims2Pack files with the Clean Installer, then remove the archive.": "entpacke sie oder installiere Sims2Pack-Dateien mit dem Clean Installer und entferne dann das Archiv.", "unzip them, or install Sims2Pack files with the Clean Installer, then remove the archive. The Unzip buttons unpack an archive right where it is, never replace a file you already have, and then move the archive to": "entpacke sie oder installiere Sims2Pack-Dateien mit dem Clean Installer und entferne dann das Archiv. Die Entpacken-Knöpfe entpacken ein Archiv genau dort, wo es liegt, ersetzen nie eine vorhandene Datei und verschieben das Archiv dann nach", ", in a folder named like the one it came from. For Sims2Pack files, \"Install with Clean Installer\" opens the pack in the Sims2Pack Clean Installer: click Install there once, then close its window. Grim Sweeper then moves the new package files next to where the pack was and puts the pack in": ", in einem Ordner mit demselben Namen wie dem ursprünglichen. Bei Sims2Pack-Dateien öffnet „Mit Clean Installer installieren“ das Pack im Sims2Pack Clean Installer: Klicke dort einmal auf Install und schließe dann das Fenster. Grim Sweeper verschiebt danach die neuen Package-Dateien neben den Ort des Packs und legt das Pack in", "Files with a doubled or changed ending, such as .package.package or .package.off. Files that do not end in .package are not loaded.": "Dateien mit doppelter oder geänderter Endung, etwa .package.package oder .package.off. Dateien, die nicht auf .package enden, werden nicht geladen.", "Files five or more folders down may not be read by the game, and very long paths can fail on Windows.": "Dateien fünf oder mehr Ordner tief werden vom Spiel eventuell nicht gelesen, und sehr lange Pfade können unter Windows scheitern.", "move them closer to the top of Downloads.": "verschiebe sie weiter nach oben in Downloads.", "Harmless leftovers: system junk files and empty folders.": "Harmlose Reste: System-Datenmüll und leere Ordner.", "Two or more files change the same piece of game behaviour, and their versions are different. Only one can be used, so part of the other mod will silently stop working.": "Zwei oder mehr Dateien ändern dasselbe Spielverhalten, und ihre Versionen sind unterschiedlich. Nur eine kann genutzt werden, also hört ein Teil des anderen Mods still auf zu funktionieren.", "check whether the files are two versions of the same mod (keep the newer one) or two different mods (check the creators' notes for compatibility). Some mods are designed to override another on purpose, so not every entry here is a problem.": "prüfe, ob die Dateien zwei Versionen desselben Mods sind (behalte die neuere) oder zwei verschiedene Mods (lies die Hinweise der Ersteller zur Kompatibilität). Manche Mods überschreiben absichtlich einen anderen, also ist nicht jeder Eintrag hier ein Problem.", "Packages with exactly the same file name, sitting in different folders, that carry the same object ID. Almost always one download installed twice, or an old and a new version of it. Only one can show up in the game.": "Packages mit genau demselben Dateinamen in verschiedenen Ordnern, die dieselbe Objekt-ID tragen. Fast immer ein doppelt installierter Download oder eine alte und eine neue Version. Nur eines kann im Spiel erscheinen.", "keep one copy, the newest if they differ.": "behalte eine Kopie, die neueste, falls sie sich unterscheiden.", "Looking for a file you have twice under the same name? When the two copies are exactly alike they are listed in": "Suchst du eine Datei, die du doppelt unter demselben Namen hast? Wenn beide Kopien genau gleich sind, stehen sie unter", "or in": "oder unter", "Packages with related names that carry the same object ID, such as a mod and its v2, a fix, a copy or an alternate version. Only one can show up in the game.": "Packages mit verwandten Namen und derselben Objekt-ID, etwa ein Mod und seine v2, ein Fix, eine Kopie oder eine Alternativversion. Nur eines kann im Spiel erscheinen.", "they are probably versions of one thing. Keep the one you want.": "es sind wahrscheinlich Versionen derselben Sache. Behalte die, die du willst.", "Packages whose names have nothing in common but carry the same object ID. These are most likely different objects fighting over one ID: only one shows up in the catalogue, or objects swap places in your lots.": "Packages, deren Namen nichts gemeinsam haben, die aber dieselbe Objekt-ID tragen. Meist sind es verschiedene Objekte, die um eine ID streiten: Nur eines erscheint im Katalog, oder Objekte tauschen auf deinen Grundstücken die Plätze.", "decide which object you want and take the other out.": "entscheide, welches Objekt du willst, und nimm das andere heraus.", "Two or more files carry the same mesh, texture or other content piece with different contents. The game uses only one of them. This is normal for a fix or an edited version, and a problem when it is an accident.": "Zwei oder mehr Dateien enthalten dasselbe Mesh, dieselbe Textur oder ein anderes Inhaltsteil mit unterschiedlichem Inhalt. Das Spiel nutzt nur eines davon. Bei einem Fix oder einer bearbeiteten Version ist das normal, aus Versehen ist es ein Problem.", "if one file is a fixed or newer version of the other, you can usually remove the older one.": "wenn eine Datei die korrigierte oder neuere Version der anderen ist, kannst du die ältere meist entfernen.", "keep one copy from each group.": "behalte eine Kopie aus jeder Gruppe.", "keep one copy from each group. \"Keep one of each\" leaves the copy in the last folder and takes the others out for testing.": "behalte eine Kopie aus jeder Gruppe. „Eins von jedem behalten“ lässt die Kopie im letzten Ordner und nimmt die anderen zum Testen heraus.", "Files with the same name in different folders that are not the same inside. Often an old and a new version of one download.": "Dateien mit demselben Namen in verschiedenen Ordnern, die innen nicht gleich sind. Oft eine alte und eine neue Version desselben Downloads.", "compare dates and sizes, and keep the version you want.": "vergleiche Datum und Größe und behalte die Version, die du willst.", "Different files that include the very same piece, for example a mesh bundled into more than one download. This is harmless. It is listed so you know the files overlap.": "Verschiedene Dateien, die genau dasselbe Teil enthalten, etwa ein Mesh, das in mehreren Downloads steckt. Das ist harmlos. Es steht hier, damit du weißt, dass sich die Dateien überschneiden.", "Does this conflict with... Paste the name of a mod to see if another file edits the same thing.": "Kollidiert das mit...? Füge den Namen eines Mods ein, um zu sehen, ob eine andere Datei dasselbe ändert.", "Paste a file name, for example: Sim Blender.package": "Füge einen Dateinamen ein, zum Beispiel: Sim Blender.package", "Check for conflicts": "Nach Konflikten suchen", "How it works": "So funktioniert es", "Paste or type the name of a file from your Downloads. The whole name or just a part of it works, with or without \".package\" at the end. If several files match, pick the one you mean from the list.": "Füge den Namen einer Datei aus deinem Downloads ein oder tippe ihn. Der ganze Name oder nur ein Teil reicht, mit oder ohne „.package“ am Ende. Passen mehrere Dateien, wähle die richtige aus der Liste.", "I then show every other file in your Downloads that carries the same piece of the game: the same behaviour, object ID, mesh or texture. For each one you see whether the two versions are different (a real conflict) or identical (harmless), which file loads last and probably wins, and the names of the shared pieces when they have one.": "Dann zeige ich alle anderen Dateien in deinem Downloads, die dasselbe Teil des Spiels enthalten: dasselbe Verhalten, dieselbe Objekt-ID, dasselbe Mesh oder dieselbe Textur. Bei jeder siehst du, ob die beiden Versionen unterschiedlich (ein echter Konflikt) oder identisch (harmlos) sind, welche Datei zuletzt lädt und wahrscheinlich gewinnt, und die Namen der gemeinsamen Teile, falls sie einen haben.", "I only compare files that were inside Downloads during this scan. Mods you took out for testing and the game's own files are not included, so use \"Scan again\" after moving things.": "Ich vergleiche nur Dateien, die bei dieser Prüfung in Downloads lagen. Zum Testen herausgenommene Mods und die eigenen Dateien des Spiels sind nicht dabei, also nutze „Erneut prüfen“, nachdem du etwas verschoben hast.", "Mod conflict": "Mod-Konflikt", "Another file changes the same game behaviour and the versions are different. Only one can work.": "Eine andere Datei ändert dasselbe Spielverhalten und die Versionen sind unterschiedlich. Nur eine kann funktionieren.", "Same object ID": "Gleiche Objekt-ID", "These files use the same object ID. Only one of them can show up in the game.": "Diese Dateien nutzen dieselbe Objekt-ID. Nur eine davon kann im Spiel erscheinen.", "Content replaced": "Inhalt ersetzt", "Another file carries the same mesh or texture with different contents. Only one is used.": "Eine andere Datei enthält dasselbe Mesh oder dieselbe Textur mit anderem Inhalt. Nur eines wird genutzt.", "Same name, different content": "Gleicher Name, anderer Inhalt", "Another file has this name with different content. One may be an old version.": "Eine andere Datei hat diesen Namen mit anderem Inhalt. Eine davon ist vielleicht eine alte Version.", "Exact copy": "Exakte Kopie", "An exact copy of this file. Harmless, but one can go.": "Eine exakte Kopie dieser Datei. Harmlos, aber eine kann weg.", "Identical shared pieces": "Identische gemeinsame Teile", "These files include the very same pieces. Harmless.": "Diese Dateien enthalten genau dieselben Teile. Harmlos.", "The files have exactly the same name.": "Die Dateien haben genau denselben Namen.", "The files have similar names, so they are probably versions of one download.": "Die Dateien haben ähnliche Namen, also sind es wahrscheinlich Versionen desselben Downloads.", "The files have different names, so they are probably different objects.": "Die Dateien haben verschiedene Namen, also sind es wahrscheinlich verschiedene Objekte.", "No conflict found.": "Kein Konflikt gefunden.", "No other file in your Downloads edits the same thing as this one.": "Keine andere Datei in deinem Downloads ändert dasselbe wie diese.", "Yes.": "Ja.", "No real conflict.": "Kein echter Konflikt.", "Only harmless overlaps found.": "Nur harmlose Überschneidungen gefunden.", "Shared with:": "Gemeinsam mit:", "Loads last and probably wins:": "Lädt zuletzt und gewinnt wahrscheinlich:", "This file loads last, so it probably wins.": "Diese Datei lädt zuletzt, also gewinnt sie wahrscheinlich.", "Show in the report": "Im Bericht anzeigen", "No package file in your Downloads has": "Keine Package-Datei in deinem Downloads hat", "in its name. Try a shorter part of the name.": "im Namen. Versuch einen kürzeren Teil des Namens.", "Paste or type a file name first.": "Füge zuerst einen Dateinamen ein oder tippe ihn.", "Describe the problem and I will write a ready message for an AI chat, with what this scan found about it.": "Beschreib das Problem, und ich schreibe eine fertige Nachricht für einen KI-Chat mit dem, was diese Prüfung dazu gefunden hat.", "Example: I installed a replacement for the police car but it does not change": "Beispiel: Ich habe einen Ersatz für das Polizeiauto installiert, aber es ändert sich nicht", "Make a prompt for an AI chat": "Einen Prompt für einen KI-Chat erstellen", "Your prompt is ready": "Dein Prompt ist fertig", "Fill in the blanks under \"Details only I know\" (you can type right in the box), then copy it and paste it into an AI chat. A screenshot of the problem helps a lot too. It shows file and folder names from inside Downloads only, never your user name or full paths.": "Füll die Lücken unter „Details, die nur ich kenne“ aus (du kannst direkt ins Feld tippen), kopiere ihn dann und füge ihn in einen KI-Chat ein. Ein Screenshot des Problems hilft auch sehr. Er zeigt nur Datei- und Ordnernamen innerhalb von Downloads, nie deinen Benutzernamen oder vollständige Pfade.", "Copy prompt": "Prompt kopieren", "Our suggestion:": "Unser Tipp:", "paste the prompt into Claude and pick the Fable model. Any AI chat can work, and none of them is always right, so treat the answer as advice: test a change by moving a file out of Downloads, never by deleting it.": "füge den Prompt in Claude ein und wähle das Modell Fable. Jeder KI-Chat kann funktionieren, und keiner hat immer recht, also sieh die Antwort als Rat: Teste eine Änderung, indem du eine Datei aus Downloads herausnimmst, nie indem du sie löschst.", "Write what is going wrong in your own words and mention the item or the creator. I pick out the important words and look for files, folders and objects in your Downloads with those names.": "Schreib mit deinen Worten, was schiefläuft, und nenn das Objekt oder den Ersteller. Ich suche die wichtigen Wörter heraus und finde Dateien, Ordner und Objekte in deinem Downloads mit diesen Namen.", "Then I write a message you can paste into an AI chat. It holds your problem, what this scan found for the matching files, and the facts about each one: size, which game it is for, the objects inside with their IDs, and the model they use. It also has a few blanks for things only you know, like when the problem happens and what you installed.": "Dann schreibe ich eine Nachricht, die du in einen KI-Chat einfügen kannst. Sie enthält dein Problem, was diese Prüfung bei den passenden Dateien gefunden hat, und die Fakten zu jeder: Größe, für welches Spiel, die Objekte darin mit ihren IDs und das verwendete Modell. Außerdem hat sie ein paar Lücken für Dinge, die nur du weißt, etwa wann das Problem auftritt und was du installiert hast.", "I work offline by matching words, so if the prompt lists no matching files, try the creator's name or part of the real file name and press the button again.": "Ich arbeite offline und vergleiche Wörter. Wenn der Prompt keine passenden Dateien zeigt, versuch den Namen des Erstellers oder einen Teil des echten Dateinamens und drück den Knopf erneut.", "Describe the problem first.": "Beschreib zuerst das Problem.", "I could not pick out the name of an item or creator. Add a word or two that would be in the file name.": "Ich konnte keinen Objekt- oder Erstellernamen erkennen. Füge ein oder zwei Wörter hinzu, die im Dateinamen stehen würden.", "No matching file found": "Keine passende Datei gefunden", "Nothing in your Downloads folder has these words in a file, folder or object name:": "Nichts in deinem Downloads hat diese Wörter in einem Datei-, Ordner- oder Objektnamen:", "The download may not be in this Downloads folder at all, or may be named very differently. Try the creator's name or part of the real file name.": "Der Download liegt vielleicht gar nicht in diesem Downloads-Ordner oder heißt ganz anders. Versuch den Namen des Erstellers oder einen Teil des echten Dateinamens.", "If you installed it as a zip or Sims2Pack, check the section \"Not installed yet\".": "Wenn du es als Zip oder Sims2Pack installiert hast, sieh im Abschnitt „Noch nicht installiert“ nach.", "Probable causes": "Wahrscheinliche Ursachen", "The scan found": "Die Prüfung", "nothing wrong": "hat nichts Falsches gefunden", "Loads over it:": "Lädt darüber:", "Other file:": "Andere Datei:", "Other files:": "Andere Dateien:", "no findings": "keine Befunde", "Also worth checking": "Auch einen Blick wert", "Copied. Paste it into your AI chat. We suggest Claude with the Fable model.": "Kopiert. Füge ihn in deinen KI-Chat ein. Wir empfehlen Claude mit dem Modell Fable.", "Copied. Paste it into your AI chat.": "Kopiert. Füge ihn in deinen KI-Chat ein.", "Press Ctrl+C to copy the selected text.": "Drück Strg+C, um den markierten Text zu kopieren.", "This file is cut short, so the game may load only part of it.": "Diese Datei ist unvollständig, also lädt das Spiel vielleicht nur einen Teil davon.", "This file is empty inside, so the game loads nothing from it. Download it again.": "Diese Datei ist innen leer, also lädt das Spiel nichts daraus. Lade sie erneut herunter.", "This file was made for another Sims game. The Sims 2 ignores it.": "Diese Datei wurde für ein anderes Sims-Spiel gemacht. Die Sims 2 ignoriert sie.", "This is still an archive. The game never loaded what is inside it.": "Das ist noch ein Archiv. Das Spiel hat den Inhalt nie geladen.", "The name does not end in .package, so the game skips this file.": "Der Name endet nicht auf .package, also überspringt das Spiel diese Datei.", "The path to this file is very long and may fail to load.": "Der Pfad dieser Datei ist sehr lang und lädt vielleicht nicht.", "This file sits five or more folders deep and may not be read.": "Diese Datei liegt fünf oder mehr Ordner tief und wird vielleicht nicht gelesen.", "It shares an object ID with another file. Only one of them can show up in the game.": "Sie teilt eine Objekt-ID mit einer anderen Datei. Nur eine davon kann im Spiel erscheinen.", "Another file has the same name with different content. You may be running an old version.": "Eine andere Datei hat denselben Namen mit anderem Inhalt. Vielleicht nutzt du eine alte Version.", "There is an exact copy of this file. Harmless, but one can go.": "Es gibt eine exakte Kopie dieser Datei. Harmlos, aber eine kann weg.", "It shares identical pieces with another file. Harmless.": "Sie teilt identische Teile mit einer anderen Datei. Harmlos.", "Another file changes the same game behaviour and loads later, so it probably wins. This file may be doing nothing.": "Eine andere Datei ändert dasselbe Spielverhalten und lädt später, gewinnt also wahrscheinlich. Diese Datei bewirkt vielleicht gar nichts.", "Another file carries the same mesh or texture and loads later, so it probably wins. This file may be doing nothing.": "Eine andere Datei enthält dasselbe Mesh oder dieselbe Textur und lädt später, gewinnt also wahrscheinlich. Diese Datei bewirkt vielleicht gar nichts.", "This file loads last and overrides part of another file. If what you expected comes from the other file, this one is blocking it.": "Diese Datei lädt zuletzt und überschreibt einen Teil einer anderen Datei. Wenn das, was du erwartet hast, aus der anderen Datei kommt, blockiert diese es.", "A replacement only works when nothing else replaces the same thing. Look for a second replacement under a different name or from another creator.": "Ein Ersatz funktioniert nur, wenn nichts anderes dasselbe ersetzt. Such nach einem zweiten Ersatz unter anderem Namen oder von einem anderen Ersteller.", "Delete the game cache files (Groups.cache and Accessory.cache in your Sims 2 documents folder), then restart the game.": "Lösche die Cache-Dateien des Spiels (Groups.cache und Accessory.cache in deinem Dokumente-Ordner von Die Sims 2) und starte das Spiel neu.", "Check the download page: it may need an expansion pack, or it may replace only one version of the item.": "Sieh dir die Download-Seite an: Vielleicht braucht es ein Erweiterungspack, oder es ersetzt nur eine Version des Objekts.", "Make sure custom content is turned on in the game options.": "Prüfe, ob eigene Inhalte in den Spieloptionen eingeschaltet sind.", "Blue flashing or invisible items usually mean a missing mesh or texture. Download the mesh again from the creator's page. A missing piece check is planned for a later version of Grim Sweeper.": "Blau blinkende oder unsichtbare Objekte bedeuten meist, dass ein Mesh oder eine Textur fehlt. Lade das Mesh erneut von der Seite des Erstellers herunter. Eine Prüfung auf fehlende Teile ist für eine spätere Version von Grim Sweeper geplant.", "Take out your newest downloads first. If the crash stops, add them back half at a time until it returns.": "Nimm zuerst deine neuesten Downloads heraus. Hören die Abstürze auf, leg sie halbweise zurück, bis sie wiederkommen.", "Delete the game cache files (Groups.cache and Accessory.cache), then restart.": "Lösche die Cache-Dateien des Spiels (Groups.cache und Accessory.cache) und starte neu.", "Items that vanish or swap places usually share an object ID with another download. See the \"Same ID\" sections.": "Objekte, die verschwinden oder die Plätze tauschen, teilen meist eine Objekt-ID mit einem anderen Download. Sieh dir die Abschnitte „Gleiche ID“ an.", "A recolour only shows up when its mesh is also installed.": "Ein Recolor erscheint nur, wenn sein Mesh auch installiert ist.", "Two mods that change the same behaviour cannot both work. See the section \"Mod conflicts\".": "Zwei Mods, die dasselbe Verhalten ändern, können nicht beide funktionieren. Sieh dir den Abschnitt „Mod-Konflikte“ an.", "Check that the mod matches your game version and expansion packs.": "Prüfe, ob der Mod zu deiner Spielversion und deinen Erweiterungspacks passt.", "Broken files and exact copies make loading slower. Clear the red and amber sections first.": "Beschädigte Dateien und exakte Kopien verlangsamen das Laden. Räum zuerst die roten und rosa Abschnitte auf.", "Take out half of your downloads and test. Repeat with the half that still has the problem until you find the file.": "Nimm die Hälfte deiner Downloads heraus und teste. Wiederhole es mit der Hälfte, die das Problem noch hat, bis du die Datei findest.", "I play The Sims 2 on PC with custom content and mods. I scanned my Downloads folder with a tool called Grim Sweeper, and I need help finding the cause of a problem.": "Ich spiele Die Sims 2 am PC mit eigenen Inhalten und Mods. Ich habe meinen Downloads-Ordner mit einem Tool namens Grim Sweeper geprüft und brauche Hilfe, die Ursache eines Problems zu finden.", "MY PROBLEM": "MEIN PROBLEM", "DETAILS ONLY I KNOW (I filled these in before sending)": "DETAILS, DIE NUR ICH KENNE (vor dem Senden ausgefüllt)", "- Game edition (Ultimate Collection, Legacy Collection, discs, or Mac Super Collection):": "- Spielversion (Ultimate Collection, Legacy Collection, Discs oder Mac Super Collection):", "- When it happens (what my Sim is doing, which NPC, vehicle or event shows up):": "- Wann es passiert (was mein Sim gerade tut, welcher NPC, welches Fahrzeug oder Ereignis auftaucht):", "- What I installed for this (file name, creator, and download link if I have it):": "- Was ich dafür installiert habe (Dateiname, Ersteller und Download-Link, falls vorhanden):", "- What I already tried:": "- Was ich schon versucht habe:", "- Did I fully close and restart the game after installing (yes / no):": "- Habe ich das Spiel nach der Installation ganz geschlossen und neu gestartet (ja / nein):", "- Was the problem already happening when I last saved (for example a car or NPC already on its way or parked):": "- War das Problem beim letzten Speichern schon im Gang (zum Beispiel ein Auto oder NPC schon unterwegs oder geparkt):", "- I can send a screenshot of the problem: yes / no": "- Ich kann einen Screenshot des Problems schicken: ja / nein", "WHAT THE SCAN FOUND FOR THE FILES THAT MATCH MY DESCRIPTION": "WAS DIE PRÜFUNG BEI DEN DATEIEN GEFUNDEN HAT, DIE ZU MEINER BESCHREIBUNG PASSEN", "Scan found no problems with the matching files.": "Die Prüfung hat bei den passenden Dateien keine Probleme gefunden.", "The tool could not pick out an item or creator name from my description, so it matched no files.": "Das Tool konnte keinen Objekt- oder Erstellernamen in meiner Beschreibung erkennen und hat daher keine Dateien gefunden.", "FILES THAT MATCH MY DESCRIPTION (paths are inside my Downloads folder, with file size, number of items inside, which game the file is for, the objects inside with their IDs, and the model each object uses)": "DATEIEN, DIE ZU MEINER BESCHREIBUNG PASSEN (Pfade innerhalb meines Downloads-Ordners, mit Dateigröße, Anzahl der Einträge, für welches Spiel die Datei ist, den Objekten darin mit ihren IDs und dem Modell jedes Objekts)", "made for another game, not The Sims 2": "für ein anderes Spiel, nicht für Die Sims 2", "not a readable package file": "keine lesbare Package-Datei", "not a .package file, the game skips it": "keine .package-Datei, das Spiel überspringt sie", "Sims 2 package, but empty": "Package für Die Sims 2, aber leer", "Sims 2 package": "Package für Die Sims 2", "MY DOWNLOADS FOLDER AT A GLANCE": "MEIN DOWNLOADS-ORDNER AUF EINEN BLICK", "WHAT THE SCAN CANNOT SEE": "WAS DIE PRÜFUNG NICHT SEHEN KANN", "Missing meshes or textures, which expansion packs I have, my game version, the game's own files, and anything outside the Downloads folder. It also cannot tell which object in the game I am looking at. \"Loads last\" in the findings is the tool's best guess from alphabetical order.": "Fehlende Meshes oder Texturen, welche Erweiterungspacks ich habe, meine Spielversion, die eigenen Dateien des Spiels und alles außerhalb des Downloads-Ordners. Sie kann auch nicht erkennen, welches Objekt im Spiel ich mir ansehe. „Lädt zuletzt“ in den Befunden ist die beste Schätzung des Tools nach alphabetischer Reihenfolge.", "COMMON CAUSES WORTH CHECKING": "HÄUFIGE URSACHEN, DIE MAN PRÜFEN SOLLTE", "- A download made for another game. The Sims 3 and The Sims 4 also use .package files, and some creators make the same item for several games.": "- Ein Download für ein anderes Spiel. Die Sims 3 und Die Sims 4 nutzen auch .package-Dateien, und manche Ersteller machen dasselbe Objekt für mehrere Spiele.", "- A file far too small for what it should hold. Objects and replacements are usually tens of KB or more, so a file of a few hundred bytes is probably empty or a failed download.": "- Eine Datei, die viel zu klein für ihren Inhalt ist. Objekte und Ersatzdateien haben meist Dutzende KB oder mehr, also ist eine Datei von ein paar hundert Bytes wahrscheinlich leer oder ein fehlgeschlagener Download.", "- A replacement made for a different object than the one I see. The game often has several objects that share one look. For example, the Law Enforcement carpool, the police who answer calls, and the Pets animal control officer all drive the same police car, and a default replacement only changes the one it was made for.": "- Ein Ersatz für ein anderes Objekt als das, das ich sehe. Das Spiel hat oft mehrere Objekte mit demselben Aussehen. Zum Beispiel fahren die Fahrgemeinschaft der Polizeikarriere, die Polizei, die auf Notrufe reagiert, und der Tierfänger aus Haustiere alle dasselbe Polizeiauto, und ein Default-Ersatz ändert nur das, wofür er gemacht wurde.", "- Another file that replaces the same thing and loads later. Files that share an object ID replace each other.": "- Eine andere Datei, die dasselbe ersetzt und später lädt. Dateien mit derselben Objekt-ID ersetzen sich gegenseitig.", "- A change made while the game was running, or an NPC or car that was already on its way when the game was saved. The game needs a full restart to pick up new downloads.": "- Eine Änderung bei laufendem Spiel oder ein NPC oder Auto, das beim Speichern schon unterwegs war. Das Spiel muss ganz neu gestartet werden, um neue Downloads zu übernehmen.", "HOW I WOULD LIKE YOU TO HELP": "WIE DU MIR HELFEN KANNST", "1. List the most probable causes, most likely first, and say why.": "1. Nenne die wahrscheinlichsten Ursachen, die wahrscheinlichste zuerst, und erklär warum.", "2. Give me step by step checks I can do, in plain language.": "2. Gib mir Schritt-für-Schritt-Prüfungen, die ich machen kann, in einfacher Sprache.", "3. If any details above are missing or you need more information, ask me up to three short questions first.": "3. Wenn oben Details fehlen oder du mehr Infos brauchst, stell mir zuerst bis zu drei kurze Fragen.", "4. If a screenshot would help, ask me for one.": "4. Wenn ein Screenshot hilft, frag mich danach.", "5. Do not tell me to delete files. Suggest moving a file out of Downloads to test, so I can put it back.": "5. Sag mir nicht, dass ich Dateien löschen soll. Schlag vor, eine Datei zum Testen aus Downloads herauszunehmen, damit ich sie zurücklegen kann.", "Mods you take out for testing go to:": "Zum Testen herausgenommene Mods landen in:", "Browse...": "Durchsuchen...", "Use the default folder": "Standardordner verwenden", "Paste a path": "Pfad einfügen", "Scan again": "Erneut prüfen", "Scanning...": "Prüfe...", "Paste a folder path, for example D:\\Sims Stuff": "Füge einen Ordnerpfad ein, zum Beispiel D:\\Sims Zeug", "Use this folder": "Diesen Ordner verwenden", "Waiting in your test folder:": "Wartet in deinem Testordner:", "These files are out of the game for now. Put one back to return it to its original folder in Downloads.": "Diese Dateien sind vorerst aus dem Spiel. Leg eine zurück, um sie in ihren ursprünglichen Ordner in Downloads zu bringen.", "The \"Take out for testing\" buttons appear when you open the report by running Grim Sweeper, and work while its window stays open.": "Die Knöpfe „Zum Testen herausnehmen“ erscheinen, wenn du den Bericht über Grim Sweeper öffnest, und funktionieren, solange sein Fenster offen bleibt.", "Grim Sweeper is closed. Run it again to move files.": "Grim Sweeper ist geschlossen. Starte es erneut, um Dateien zu verschieben.", "Take out for testing": "Zum Testen herausnehmen", "Put back in Downloads": "Zurück in Downloads", "Out for testing": "Zum Testen draußen", "Something went wrong.": "Etwas ist schiefgelaufen.", "Back to the default folder.": "Zurück zum Standardordner.", "A folder window is opening. It may appear behind this browser window.": "Ein Ordnerfenster öffnet sich. Es erscheint vielleicht hinter diesem Browserfenster.", "No folder picked, nothing changed.": "Kein Ordner gewählt, nichts geändert.", "Paste a folder path first.": "Füge zuerst einen Ordnerpfad ein.", "Nothing left to take out here.": "Hier gibt es nichts mehr herauszunehmen.", "Nothing here is out for testing.": "Nichts hier ist zum Testen draußen.", "Take out all in this section": "Alles in diesem Abschnitt herausnehmen", "Take out all in this group": "Alles in dieser Gruppe herausnehmen", "Put all back": "Alles zurücklegen", "Keep one of each, take out the rest": "Eins von jedem behalten, den Rest herausnehmen", "Keep the last one, take out the rest": "Den letzten behalten, den Rest herausnehmen", "Nothing to do: every group here already has just one copy in Downloads.": "Nichts zu tun: Jede Gruppe hier hat schon nur eine Kopie in Downloads.", "Nothing to do: every ID here already has just one file in Downloads.": "Nichts zu tun: Jede ID hier hat schon nur eine Datei in Downloads.", "last folder": "letzter Ordner", "Move out": "Herausnehmen", "Put back": "Zurücklegen", "Moved out": "Herausgenommen", "All moved out": "Alle herausgenommen", "Unzipped": "Entpackt", "Unzipping...": "Entpacke...", "Unzip here": "Hier entpacken", "All unzipped": "Alle entpackt", "Done. Press \"Scan again\" to check the new files.": "Fertig. Klicke auf „Erneut prüfen“, um die neuen Dateien zu prüfen.", "Install with Clean Installer": "Mit Clean Installer installieren", "Put away": "Weggeräumt", "Installed": "Installiert", "Waiting for the Clean Installer window...": "Warte auf das Fenster des Clean Installers...", "If Windows asks for permission to open the Clean Installer, choose Yes.": "Wenn Windows um Erlaubnis bittet, den Clean Installer zu öffnen, wähle Ja.", "The Clean Installer closed right away and nothing new appeared.": "Der Clean Installer hat sich sofort geschlossen, und nichts Neues ist aufgetaucht.", "Nothing new appeared in Downloads, Teleport, LotCatalog or SavedSims, so the pack stays here.": "Nichts Neues ist in Downloads, Teleport, LotCatalog oder SavedSims aufgetaucht, also bleibt das Pack hier.", "If you did install it, use \"Put the pack away\".": "Wenn du es doch installiert hast, nutze „Pack wegräumen“.", "Put the pack away": "Pack wegräumen", "Sims2Pack Clean Installer:": "Sims2Pack Clean Installer:", "Not found": "Nicht gefunden", "Change folder": "Ordner ändern", "Paste the Clean Installer folder, for example D:\\Sims 2 Clean Installer": "Füge den Ordner des Clean Installers ein, zum Beispiel D:\\Sims 2 Clean Installer", "wrong host": "falscher Host", "this report is out of date, close it and run Grim Sweeper again": "dieser Bericht ist veraltet, schließ ihn und starte Grim Sweeper erneut", "wrong method": "falsche Methode", "bad request": "ungültige Anfrage", "empty path": "leerer Pfad", "not a relative path": "kein relativer Pfad", "not a path inside the folder": "kein Pfad innerhalb des Ordners", "only .package files can be moved": "nur .package-Dateien können verschoben werden", "the file is no longer there": "die Datei ist nicht mehr da", "that is not a normal file": "das ist keine normale Datei", "a file with this name is already in the other folder, nothing was moved": "eine Datei mit diesem Namen liegt schon im anderen Ordner, nichts wurde verschoben", "a file with this name is already in Grimsweeper_empty, nothing was moved": "eine Datei mit diesem Namen liegt schon in Grimsweeper_empty, nichts wurde verschoben", "a file with this name is already in Downloads, nothing was moved": "eine Datei mit diesem Namen liegt schon in Downloads, nichts wurde verschoben", "the copy did not match the original": "die Kopie stimmte nicht mit dem Original überein", "no folder chosen": "kein Ordner gewählt", "that is not a full folder path": "das ist kein vollständiger Ordnerpfad", "that folder does not exist": "dieser Ordner existiert nicht", "that folder is inside Downloads, so the game would still load the mods. Pick a folder outside Downloads": "dieser Ordner liegt in Downloads, also würde das Spiel die Mods weiter laden. Wähle einen Ordner außerhalb von Downloads", "that folder contains your Downloads folder. Pick a different one": "dieser Ordner enthält deinen Downloads-Ordner. Wähle einen anderen", "I could not open the folder window here. Paste the folder path below.": "Ich konnte das Ordnerfenster hier nicht öffnen. Füge den Ordnerpfad unten ein.", "the archive is no longer there": "das Archiv ist nicht mehr da", "only .zip, .rar and .7z files can be unpacked here": "hier lassen sich nur .zip-, .rar- und .7z-Dateien entpacken", "the archive is empty, so nothing was unpacked and it stays where it is": "das Archiv ist leer, also wurde nichts entpackt und es bleibt, wo es ist", "the archive is too large": "das Archiv ist zu groß", "only .Sims2Pack files can be installed here": "hier lassen sich nur .Sims2Pack-Dateien installieren", "the Sims2Pack Clean Installer only runs on Windows": "der Sims2Pack Clean Installer läuft nur unter Windows", "I could not find the Sims2Pack Clean Installer. Set its folder under \"Not installed yet\"": "Ich habe den Sims2Pack Clean Installer nicht gefunden. Gib seinen Ordner unter „Noch nicht installiert“ an", "Windows asked for permission to open the Clean Installer and the answer was No, so nothing was installed": "Windows hat um Erlaubnis gebeten, den Clean Installer zu öffnen, und die Antwort war Nein, also wurde nichts installiert", "the Clean Installer needs administrator permission and I could not open it that way. Try running Grim Sweeper itself as administrator (right click, Run as administrator)": "der Clean Installer braucht Administratorrechte, und ich konnte ihn so nicht öffnen. Versuch, Grim Sweeper selbst als Administrator zu starten (Rechtsklick, Als Administrator ausführen)", "the pack is no longer there": "das Pack ist nicht mehr da", "the Clean Installer stayed open for more than 30 minutes, so I stopped waiting. Nothing was moved": "der Clean Installer war länger als 30 Minuten offen, also habe ich aufgehört zu warten. Nichts wurde verschoben", "a Clean Installer window is already open. Finish with that one first": "ein Fenster des Clean Installers ist schon offen. Mach zuerst damit fertig", "not a package file (missing DBPF signature)": "keine Package-Datei (DBPF-Signatur fehlt)", "file is cut short (index points past the end of the file)": "die Datei ist unvollständig (der Index zeigt über das Dateiende hinaus)", "file is empty (0 bytes)": "die Datei ist leer (0 Bytes)", "Close Grim Sweeper": "Grim Sweeper beenden", "Grim Sweeper is closed. You can close this tab now.": "Grim Sweeper ist beendet. Du kannst diesen Tab jetzt schließen."}, "it": {"a Downloads checker for The Sims 2": "un controllore della cartella Downloads di The Sims 2", "Sul sul! Here is what I found in your Downloads.": "Sul sul! Ecco cosa ho trovato nella tua cartella Downloads.", "package files": "file package", "total size": "dimensione totale", "folders": "cartelle", "resources inside them": "risorse al loro interno", "things worth a look": "cose da controllare", "Language": "Lingua", "Choose where to start:": "Scegli da dove iniziare:", "Broken or unreadable files": "File danneggiati o illeggibili", "Files cut short": "File incompleti", "Empty packages": "Package vuoti", "Files made for another game": "File fatti per un altro gioco", "Not installed yet": "Non ancora installati", "Switched off or misnamed": "Disattivati o con nome sbagliato", "Buried too deep or path too long": "Troppo in profondità o percorso troppo lungo", "Tidy up": "Pulizia", "Mod conflicts": "Conflitti tra mod", "Same ID, same file name": "Stesso ID, stesso nome di file", "Same ID, similar file names": "Stesso ID, nomi di file simili", "Same ID, different file names": "Stesso ID, nomi di file diversi", "Content replaced by another file": "Contenuto sostituito da un altro file", "Identical files": "File identici", "Same file name, different content": "Stesso nome, contenuto diverso", "Shared pieces that are identical": "Pezzi condivisi identici", "Files nobody is looking after: broken, unread or left behind.": "File di cui nessuno si occupa: danneggiati, non letti o abbandonati.", "Mods and content that cannot behave together. She has noticed.": "Mod e contenuti che non sanno comportarsi insieme. Lei se n'è accorta.", "Time to say goodbye to the extra copies.": "È ora di salutare le copie in più.", "He takes a mod away for testing. Unlike the real one, he brings it back.": "Si porta via un mod per i test. A differenza di quello vero, lo riporta.", "Something is on fire in your game? Describe it and take the problem to an AI chat.": "Qualcosa va a fuoco nel tuo gioco? Descrivilo e porta il problema a una chat di IA.", "Filter by file or folder name...": "Filtra per nome di file o cartella...", "Hide reviewed": "Nascondi controllati", "Clear all checks": "Togli tutti i segni", "Collapse all": "Comprimi tutto", "Expand all": "Espandi tutto", "Your browser is not saving checks for this file, they will reset when you close it.": "Il tuo browser non salva i segni di questo file, spariranno quando lo chiudi.", "Reviewed": "Controllato", "all reviewed": "tutto controllato", "Clear every Reviewed check in this report?": "Togliere tutti i segni di Controllato da questo rapporto?", "Click to collapse or expand": "Clicca per comprimere o espandere", "What to do:": "Cosa fare:", "Nothing found. All clear here.": "Niente trovato. Qui è tutto a posto.", "loads last, likely wins": "carica per ultimo, probabilmente vince", "identical": "identico", "different": "diverso", "These are not valid package files. The game cannot use them, and a broken file can slow loading or cause crashes.": "Questi non sono file package validi. Il gioco non può usarli, e un file danneggiato può rallentare il caricamento o causare crash.", "remove them and download a fresh copy.": "rimuovili e scarica una copia nuova.", "Part of the file is missing, usually from an interrupted download or a bad unzip.": "Manca una parte del file, di solito per un download interrotto o un'estrazione fatta male.", "download these again.": "scaricali di nuovo.", "These look like normal package files, but there is nothing inside them. The game opens them, finds nothing to use, and carries on without a word, so whatever you installed them for (a default replacement, an object, a mod) never shows up. This usually means a download failed, an archive did not unzip properly, or the file was saved while empty.": "Sembrano normali file package, ma dentro non c'è niente. Il gioco li apre, non trova nulla da usare e va avanti senza dire niente, quindi ciò per cui li hai installati (un sostituto default, un oggetto, una mod) non compare mai. Di solito significa che un download non è riuscito, che un archivio non è stato estratto bene o che il file è stato salvato vuoto.", "download these again from the creator's page. Objects and replacements are usually tens of KB or more, so a new copy of only a few hundred bytes is empty too. In that case unzip the download first or try another browser.": "scaricali di nuovo dalla pagina del creatore. Oggetti e sostituti di solito pesano decine di KB o più, quindi una copia nuova di poche centinaia di byte è vuota anche lei. In quel caso estrai prima il download o prova un altro browser.", "download these again from the creator's page. Objects and replacements are usually tens of KB or more, so a new copy of only a few hundred bytes is empty too. In that case unzip the download first or try another browser. The Move buttons put the empty files in": "scaricali di nuovo dalla pagina del creatore. Oggetti e sostituti di solito pesano decine di KB o più, quindi una copia nuova di poche centinaia di byte è vuota anche lei. In quel caso estrai prima il download o prova un altro browser. I pulsanti per spostare mettono i file vuoti in", ", in the same folders they had in Downloads, and you can put them back at any time.": ", nelle stesse cartelle che avevano in Downloads, e puoi rimetterli quando vuoi.", "Sims 3 and Sims 4 also use .package files, but The Sims 2 cannot read them.": "Anche The Sims 3 e The Sims 4 usano file .package, ma The Sims 2 non riesce a leggerli.", "move these out of your Sims 2 Downloads folder.": "toglili dalla tua cartella Downloads di The Sims 2.", "Zip, rar, 7z and Sims2Pack files do nothing while they sit in Downloads.": "I file zip, rar, 7z e Sims2Pack non fanno niente finché restano in Downloads.", "unzip them, or install Sims2Pack files with the Clean Installer, then remove the archive.": "estraili, o installa i Sims2Pack con il Clean Installer, poi rimuovi l'archivio.", "unzip them, or install Sims2Pack files with the Clean Installer, then remove the archive. The Unzip buttons unpack an archive right where it is, never replace a file you already have, and then move the archive to": "estraili, o installa i Sims2Pack con il Clean Installer, poi rimuovi l'archivio. I pulsanti per estrarre aprono l'archivio proprio dove si trova, non sostituiscono mai un file che hai già e poi spostano l'archivio in", ", in a folder named like the one it came from. For Sims2Pack files, \"Install with Clean Installer\" opens the pack in the Sims2Pack Clean Installer: click Install there once, then close its window. Grim Sweeper then moves the new package files next to where the pack was and puts the pack in": ", in una cartella con lo stesso nome di quella di origine. Per i file Sims2Pack, \"Installa con Clean Installer\" apre il pack nel Sims2Pack Clean Installer: clicca una volta su Install, poi chiudi la finestra. Poi Grim Sweeper sposta i nuovi file package accanto a dove si trovava il pack e mette il pack in", "Files with a doubled or changed ending, such as .package.package or .package.off. Files that do not end in .package are not loaded.": "File con l'estensione ripetuta o cambiata, come .package.package o .package.off. I file che non finiscono in .package non vengono caricati.", "Files five or more folders down may not be read by the game, and very long paths can fail on Windows.": "Il gioco potrebbe non leggere i file che si trovano a cinque o più cartelle di profondità, e i percorsi molto lunghi possono fallire su Windows.", "move them closer to the top of Downloads.": "spostali più vicino alla cima di Downloads.", "Harmless leftovers: system junk files and empty folders.": "Avanzi innocui: file spazzatura del sistema e cartelle vuote.", "Two or more files change the same piece of game behaviour, and their versions are different. Only one can be used, so part of the other mod will silently stop working.": "Due o più file cambiano la stessa parte del comportamento del gioco, e le versioni sono diverse. Se ne può usare solo uno, quindi una parte dell'altra mod smetterà di funzionare senza avvisare.", "check whether the files are two versions of the same mod (keep the newer one) or two different mods (check the creators' notes for compatibility). Some mods are designed to override another on purpose, so not every entry here is a problem.": "controlla se i file sono due versioni della stessa mod (tieni la più recente) o due mod diverse (leggi le note dei creatori sulla compatibilità). Alcune mod sono fatte apposta per sostituirne un'altra, quindi non tutto qui è un problema.", "Packages with exactly the same file name, sitting in different folders, that carry the same object ID. Almost always one download installed twice, or an old and a new version of it. Only one can show up in the game.": "Package con esattamente lo stesso nome, in cartelle diverse, che hanno lo stesso ID oggetto. Quasi sempre è un download installato due volte, o una versione vecchia e una nuova. Solo uno può comparire nel gioco.", "keep one copy, the newest if they differ.": "tieni una copia, la più recente se sono diverse.", "Looking for a file you have twice under the same name? When the two copies are exactly alike they are listed in": "Cerchi un file che hai due volte con lo stesso nome? Quando le due copie sono esattamente uguali compaiono in", "or in": "o in", "Packages with related names that carry the same object ID, such as a mod and its v2, a fix, a copy or an alternate version. Only one can show up in the game.": "Package con nomi simili che hanno lo stesso ID oggetto, come una mod e la sua v2, una correzione, una copia o una versione alternativa. Solo uno può comparire nel gioco.", "they are probably versions of one thing. Keep the one you want.": "probabilmente sono versioni della stessa cosa. Tieni quella che vuoi.", "Packages whose names have nothing in common but carry the same object ID. These are most likely different objects fighting over one ID: only one shows up in the catalogue, or objects swap places in your lots.": "Package i cui nomi non hanno niente in comune ma che hanno lo stesso ID oggetto. Molto probabilmente sono oggetti diversi che litigano per un ID: solo uno compare nel catalogo, o gli oggetti si scambiano di posto nei tuoi lotti.", "decide which object you want and take the other out.": "decidi quale oggetto vuoi e togli l'altro.", "Two or more files carry the same mesh, texture or other content piece with different contents. The game uses only one of them. This is normal for a fix or an edited version, and a problem when it is an accident.": "Due o più file contengono la stessa mesh, texture o altro pezzo di contenuto, ma diverso all'interno. Il gioco ne usa solo uno. È normale per una correzione o una versione modificata, ed è un problema quando succede per sbaglio.", "if one file is a fixed or newer version of the other, you can usually remove the older one.": "se un file è la versione corretta o più recente dell'altro, di solito puoi rimuovere quello più vecchio.", "keep one copy from each group.": "tieni una copia per ogni gruppo.", "keep one copy from each group. \"Keep one of each\" leaves the copy in the last folder and takes the others out for testing.": "tieni una copia per ogni gruppo. \"Tieni uno per tipo\" lascia la copia dell'ultima cartella e toglie le altre per i test.", "Files with the same name in different folders that are not the same inside. Often an old and a new version of one download.": "File con lo stesso nome in cartelle diverse che non sono uguali all'interno. Spesso una versione vecchia e una nuova dello stesso download.", "compare dates and sizes, and keep the version you want.": "confronta date e dimensioni, e tieni la versione che vuoi.", "Different files that include the very same piece, for example a mesh bundled into more than one download. This is harmless. It is listed so you know the files overlap.": "File diversi che includono esattamente lo stesso pezzo, per esempio una mesh inclusa in più di un download. È innocuo. È elencato perché tu sappia che i file si sovrappongono.", "Does this conflict with... Paste the name of a mod to see if another file edits the same thing.": "Questo va in conflitto con...? Incolla il nome di una mod per vedere se un altro file cambia la stessa cosa.", "Paste a file name, for example: Sim Blender.package": "Incolla un nome di file, per esempio: Sim Blender.package", "Check for conflicts": "Cerca conflitti", "How it works": "Come funziona", "Paste or type the name of a file from your Downloads. The whole name or just a part of it works, with or without \".package\" at the end. If several files match, pick the one you mean from the list.": "Incolla o scrivi il nome di un file della tua Downloads. Va bene il nome intero o solo una parte, con o senza \".package\" alla fine. Se corrispondono più file, scegli quello giusto dall'elenco.", "I then show every other file in your Downloads that carries the same piece of the game: the same behaviour, object ID, mesh or texture. For each one you see whether the two versions are different (a real conflict) or identical (harmless), which file loads last and probably wins, and the names of the shared pieces when they have one.": "Poi ti mostro tutti gli altri file della tua Downloads che contengono lo stesso pezzo del gioco: lo stesso comportamento, ID oggetto, mesh o texture. Per ognuno vedi se le due versioni sono diverse (un vero conflitto) o identiche (innocuo), quale file carica per ultimo e probabilmente vince, e i nomi dei pezzi condivisi quando ce l'hanno.", "I only compare files that were inside Downloads during this scan. Mods you took out for testing and the game's own files are not included, so use \"Scan again\" after moving things.": "Confronto solo i file che erano in Downloads durante questa scansione. Le mod che hai tolto per i test e i file del gioco stesso non sono inclusi, quindi usa \"Scansiona di nuovo\" dopo aver spostato qualcosa.", "Mod conflict": "Conflitto tra mod", "Another file changes the same game behaviour and the versions are different. Only one can work.": "Un altro file cambia lo stesso comportamento del gioco e le versioni sono diverse. Solo uno può funzionare.", "Same object ID": "Stesso ID oggetto", "These files use the same object ID. Only one of them can show up in the game.": "Questi file usano lo stesso ID oggetto. Solo uno di loro può comparire nel gioco.", "Content replaced": "Contenuto sostituito", "Another file carries the same mesh or texture with different contents. Only one is used.": "Un altro file contiene la stessa mesh o texture, ma diversa all'interno. Ne viene usata solo una.", "Same name, different content": "Stesso nome, contenuto diverso", "Another file has this name with different content. One may be an old version.": "Un altro file ha questo nome con contenuto diverso. Uno potrebbe essere una versione vecchia.", "Exact copy": "Copia esatta", "An exact copy of this file. Harmless, but one can go.": "Una copia esatta di questo file. Innocua, ma una può andare via.", "Identical shared pieces": "Pezzi condivisi identici", "These files include the very same pieces. Harmless.": "Questi file includono esattamente gli stessi pezzi. Innocuo.", "The files have exactly the same name.": "I file hanno esattamente lo stesso nome.", "The files have similar names, so they are probably versions of one download.": "I file hanno nomi simili, quindi probabilmente sono versioni dello stesso download.", "The files have different names, so they are probably different objects.": "I file hanno nomi diversi, quindi probabilmente sono oggetti diversi.", "No conflict found.": "Nessun conflitto trovato.", "No other file in your Downloads edits the same thing as this one.": "Nessun altro file della tua Downloads cambia la stessa cosa di questo.", "Yes.": "Sì.", "No real conflict.": "Nessun vero conflitto.", "Only harmless overlaps found.": "Trovate solo sovrapposizioni innocue.", "Shared with:": "Condiviso con:", "Loads last and probably wins:": "Carica per ultimo e probabilmente vince:", "This file loads last, so it probably wins.": "Questo file carica per ultimo, quindi probabilmente vince.", "Show in the report": "Mostra nel rapporto", "No package file in your Downloads has": "Nessun file package della tua Downloads ha", "in its name. Try a shorter part of the name.": "nel nome. Prova una parte più corta del nome.", "Paste or type a file name first.": "Prima incolla o scrivi un nome di file.", "Describe the problem and I will write a ready message for an AI chat, with what this scan found about it.": "Descrivi il problema e ti scrivo un messaggio pronto per una chat di IA, con quello che questa scansione ha trovato al riguardo.", "Example: I installed a replacement for the police car but it does not change": "Esempio: ho installato un sostituto per l'auto della polizia ma non cambia", "Make a prompt for an AI chat": "Crea un prompt per una chat di IA", "Your prompt is ready": "Il tuo prompt è pronto", "Fill in the blanks under \"Details only I know\" (you can type right in the box), then copy it and paste it into an AI chat. A screenshot of the problem helps a lot too. It shows file and folder names from inside Downloads only, never your user name or full paths.": "Compila gli spazi sotto \"Dettagli che so solo io\" (puoi scrivere direttamente nel riquadro), poi copialo e incollalo in una chat di IA. Anche uno screenshot del problema aiuta molto. Mostra solo nomi di file e cartelle dentro Downloads, mai il tuo nome utente o percorsi completi.", "Copy prompt": "Copia prompt", "Our suggestion:": "Il nostro consiglio:", "paste the prompt into Claude and pick the Fable model. Any AI chat can work, and none of them is always right, so treat the answer as advice: test a change by moving a file out of Downloads, never by deleting it.": "incolla il prompt in Claude e scegli il modello Fable. Qualsiasi chat di IA può andare bene, e nessuna ha sempre ragione, quindi prendi la risposta come un consiglio: prova una modifica togliendo un file da Downloads, mai cancellandolo.", "Write what is going wrong in your own words and mention the item or the creator. I pick out the important words and look for files, folders and objects in your Downloads with those names.": "Scrivi con parole tue cosa non va e cita l'oggetto o il creatore. Prendo le parole importanti e cerco file, cartelle e oggetti nella tua Downloads con quei nomi.", "Then I write a message you can paste into an AI chat. It holds your problem, what this scan found for the matching files, and the facts about each one: size, which game it is for, the objects inside with their IDs, and the model they use. It also has a few blanks for things only you know, like when the problem happens and what you installed.": "Poi scrivo un messaggio che puoi incollare in una chat di IA. Contiene il tuo problema, quello che questa scansione ha trovato nei file corrispondenti e i dati di ognuno: dimensione, per quale gioco è, gli oggetti dentro con i loro ID e il modello che usano. Ha anche qualche spazio per le cose che sai solo tu, come quando succede il problema e cosa hai installato.", "I work offline by matching words, so if the prompt lists no matching files, try the creator's name or part of the real file name and press the button again.": "Lavoro offline confrontando parole, quindi se il prompt non elenca file corrispondenti, prova con il nome del creatore o con parte del nome reale del file e premi di nuovo il pulsante.", "Describe the problem first.": "Prima descrivi il problema.", "I could not pick out the name of an item or creator. Add a word or two that would be in the file name.": "Non sono riuscito a riconoscere il nome di un oggetto o di un creatore. Aggiungi una o due parole che sarebbero nel nome del file.", "No matching file found": "Nessun file corrispondente trovato", "Nothing in your Downloads folder has these words in a file, folder or object name:": "Niente nella tua Downloads ha queste parole nel nome di un file, cartella o oggetto:", "The download may not be in this Downloads folder at all, or may be named very differently. Try the creator's name or part of the real file name.": "Il download potrebbe non essere affatto in questa cartella Downloads, o avere un nome molto diverso. Prova con il nome del creatore o con parte del nome reale del file.", "If you installed it as a zip or Sims2Pack, check the section \"Not installed yet\".": "Se l'hai installato come zip o Sims2Pack, guarda la sezione \"Non ancora installati\".", "Probable causes": "Cause probabili", "The scan found": "La scansione", "nothing wrong": "non ha trovato niente di sbagliato", "Loads over it:": "Carica sopra di lui:", "Other file:": "Altro file:", "Other files:": "Altri file:", "no findings": "nessun risultato", "Also worth checking": "Vale la pena controllare anche", "Copied. Paste it into your AI chat. We suggest Claude with the Fable model.": "Copiato. Incollalo nella tua chat di IA. Ti consigliamo Claude con il modello Fable.", "Copied. Paste it into your AI chat.": "Copiato. Incollalo nella tua chat di IA.", "Press Ctrl+C to copy the selected text.": "Premi Ctrl+C per copiare il testo selezionato.", "This file is cut short, so the game may load only part of it.": "Questo file è incompleto, quindi il gioco potrebbe caricarne solo una parte.", "This file is empty inside, so the game loads nothing from it. Download it again.": "Questo file è vuoto all'interno, quindi il gioco non ne carica nulla. Scaricalo di nuovo.", "This file was made for another Sims game. The Sims 2 ignores it.": "Questo file è stato fatto per un altro gioco The Sims. The Sims 2 lo ignora.", "This is still an archive. The game never loaded what is inside it.": "Questo è ancora un archivio. Il gioco non ha mai caricato quello che c'è dentro.", "The name does not end in .package, so the game skips this file.": "Il nome non finisce in .package, quindi il gioco salta questo file.", "The path to this file is very long and may fail to load.": "Il percorso di questo file è molto lungo e potrebbe non caricarsi.", "This file sits five or more folders deep and may not be read.": "Questo file si trova a cinque o più cartelle di profondità e potrebbe non essere letto.", "It shares an object ID with another file. Only one of them can show up in the game.": "Condivide un ID oggetto con un altro file. Solo uno dei due può comparire nel gioco.", "Another file has the same name with different content. You may be running an old version.": "Un altro file ha lo stesso nome con contenuto diverso. Forse stai usando una versione vecchia.", "There is an exact copy of this file. Harmless, but one can go.": "Esiste una copia esatta di questo file. Innocua, ma una può andare via.", "It shares identical pieces with another file. Harmless.": "Condivide pezzi identici con un altro file. Innocuo.", "Another file changes the same game behaviour and loads later, so it probably wins. This file may be doing nothing.": "Un altro file cambia lo stesso comportamento del gioco e carica dopo, quindi probabilmente vince. Questo file forse non sta facendo niente.", "Another file carries the same mesh or texture and loads later, so it probably wins. This file may be doing nothing.": "Un altro file contiene la stessa mesh o texture e carica dopo, quindi probabilmente vince. Questo file forse non sta facendo niente.", "This file loads last and overrides part of another file. If what you expected comes from the other file, this one is blocking it.": "Questo file carica per ultimo e sostituisce parte di un altro file. Se quello che ti aspettavi viene dall'altro file, questo lo sta bloccando.", "A replacement only works when nothing else replaces the same thing. Look for a second replacement under a different name or from another creator.": "Un sostituto funziona solo quando nient'altro sostituisce la stessa cosa. Cerca un secondo sostituto con un altro nome o di un altro creatore.", "Delete the game cache files (Groups.cache and Accessory.cache in your Sims 2 documents folder), then restart the game.": "Cancella i file di cache del gioco (Groups.cache e Accessory.cache nella tua cartella documenti di The Sims 2), poi riavvia il gioco.", "Check the download page: it may need an expansion pack, or it may replace only one version of the item.": "Controlla la pagina di download: potrebbe servire un'espansione, o sostituire solo una versione dell'oggetto.", "Make sure custom content is turned on in the game options.": "Assicurati che i contenuti personalizzati siano attivi nelle opzioni del gioco.", "Blue flashing or invisible items usually mean a missing mesh or texture. Download the mesh again from the creator's page. A missing piece check is planned for a later version of Grim Sweeper.": "Oggetti che lampeggiano in blu o invisibili di solito significano che manca una mesh o una texture. Scarica di nuovo la mesh dalla pagina del creatore. Un controllo dei pezzi mancanti è previsto per una versione futura di Grim Sweeper.", "Take out your newest downloads first. If the crash stops, add them back half at a time until it returns.": "Togli prima i tuoi download più recenti. Se il crash si ferma, rimettili a metà per volta finché non torna.", "Delete the game cache files (Groups.cache and Accessory.cache), then restart.": "Cancella i file di cache del gioco (Groups.cache e Accessory.cache), poi riavvia.", "Items that vanish or swap places usually share an object ID with another download. See the \"Same ID\" sections.": "Gli oggetti che spariscono o si scambiano di posto di solito condividono un ID oggetto con un altro download. Guarda le sezioni \"Stesso ID\".", "A recolour only shows up when its mesh is also installed.": "Un recolor compare solo se è installata anche la sua mesh.", "Two mods that change the same behaviour cannot both work. See the section \"Mod conflicts\".": "Due mod che cambiano lo stesso comportamento non possono funzionare entrambe. Guarda la sezione \"Conflitti tra mod\".", "Check that the mod matches your game version and expansion packs.": "Controlla che la mod sia adatta alla tua versione del gioco e alle tue espansioni.", "Broken files and exact copies make loading slower. Clear the red and amber sections first.": "I file danneggiati e le copie esatte rallentano il caricamento. Sistema prima le sezioni rosse e rosa.", "Take out half of your downloads and test. Repeat with the half that still has the problem until you find the file.": "Togli metà dei tuoi download e prova. Ripeti con la metà che ha ancora il problema finché non trovi il file.", "I play The Sims 2 on PC with custom content and mods. I scanned my Downloads folder with a tool called Grim Sweeper, and I need help finding the cause of a problem.": "Gioco a The Sims 2 su PC con contenuti personalizzati e mod. Ho scansionato la mia cartella Downloads con uno strumento chiamato Grim Sweeper e ho bisogno di aiuto per trovare la causa di un problema.", "MY PROBLEM": "IL MIO PROBLEMA", "DETAILS ONLY I KNOW (I filled these in before sending)": "DETTAGLI CHE SO SOLO IO (compilati prima di inviare)", "- Game edition (Ultimate Collection, Legacy Collection, discs, or Mac Super Collection):": "- Edizione del gioco (Ultimate Collection, Legacy Collection, dischi o Mac Super Collection):", "- When it happens (what my Sim is doing, which NPC, vehicle or event shows up):": "- Quando succede (cosa sta facendo il mio Sim, quale PNG, veicolo o evento compare):", "- What I installed for this (file name, creator, and download link if I have it):": "- Cosa ho installato per questo (nome del file, creatore e link di download se ce l'ho):", "- What I already tried:": "- Cosa ho già provato:", "- Did I fully close and restart the game after installing (yes / no):": "- Ho chiuso del tutto e riavviato il gioco dopo l'installazione (sì / no):", "- Was the problem already happening when I last saved (for example a car or NPC already on its way or parked):": "- Il problema stava già succedendo quando ho salvato l'ultima volta (per esempio un'auto o un PNG già in arrivo o parcheggiato):", "- I can send a screenshot of the problem: yes / no": "- Posso mandare uno screenshot del problema: sì / no", "WHAT THE SCAN FOUND FOR THE FILES THAT MATCH MY DESCRIPTION": "COSA HA TROVATO LA SCANSIONE NEI FILE CHE CORRISPONDONO ALLA MIA DESCRIZIONE", "Scan found no problems with the matching files.": "La scansione non ha trovato problemi nei file corrispondenti.", "The tool could not pick out an item or creator name from my description, so it matched no files.": "Lo strumento non è riuscito a riconoscere il nome di un oggetto o di un creatore nella mia descrizione, quindi non ha trovato file.", "FILES THAT MATCH MY DESCRIPTION (paths are inside my Downloads folder, with file size, number of items inside, which game the file is for, the objects inside with their IDs, and the model each object uses)": "FILE CHE CORRISPONDONO ALLA MIA DESCRIZIONE (i percorsi sono dentro la mia cartella Downloads, con dimensione del file, numero di elementi, per quale gioco è, gli oggetti dentro con i loro ID e il modello usato da ogni oggetto)", "made for another game, not The Sims 2": "fatto per un altro gioco, non per The Sims 2", "not a readable package file": "non è un file package leggibile", "not a .package file, the game skips it": "non è un file .package, il gioco lo salta", "Sims 2 package, but empty": "package di The Sims 2, ma vuoto", "Sims 2 package": "package di The Sims 2", "MY DOWNLOADS FOLDER AT A GLANCE": "LA MIA CARTELLA DOWNLOADS IN BREVE", "WHAT THE SCAN CANNOT SEE": "COSA LA SCANSIONE NON PUÒ VEDERE", "Missing meshes or textures, which expansion packs I have, my game version, the game's own files, and anything outside the Downloads folder. It also cannot tell which object in the game I am looking at. \"Loads last\" in the findings is the tool's best guess from alphabetical order.": "Mesh o texture mancanti, quali espansioni ho, la mia versione del gioco, i file del gioco stesso e qualsiasi cosa fuori dalla cartella Downloads. Non può nemmeno sapere quale oggetto del gioco sto guardando. \"Carica per ultimo\" nei risultati è la migliore ipotesi dello strumento in base all'ordine alfabetico.", "COMMON CAUSES WORTH CHECKING": "CAUSE COMUNI DA CONTROLLARE", "- A download made for another game. The Sims 3 and The Sims 4 also use .package files, and some creators make the same item for several games.": "- Un download fatto per un altro gioco. Anche The Sims 3 e The Sims 4 usano file .package, e alcuni creatori fanno lo stesso oggetto per più giochi.", "- A file far too small for what it should hold. Objects and replacements are usually tens of KB or more, so a file of a few hundred bytes is probably empty or a failed download.": "- Un file troppo piccolo per quello che dovrebbe contenere. Oggetti e sostituti di solito pesano decine di KB o più, quindi un file di poche centinaia di byte probabilmente è vuoto o è un download non riuscito.", "- A replacement made for a different object than the one I see. The game often has several objects that share one look. For example, the Law Enforcement carpool, the police who answer calls, and the Pets animal control officer all drive the same police car, and a default replacement only changes the one it was made for.": "- Un sostituto fatto per un oggetto diverso da quello che vedo. Il gioco spesso ha più oggetti che condividono lo stesso aspetto. Per esempio, l'auto di servizio della carriera di polizia, la polizia che risponde alle chiamate e l'accalappiacani di Animali a Pelo-sì guidano tutti la stessa auto della polizia, e un sostituto default cambia solo quello per cui è stato fatto.", "- Another file that replaces the same thing and loads later. Files that share an object ID replace each other.": "- Un altro file che sostituisce la stessa cosa e carica dopo. I file che condividono un ID oggetto si sostituiscono a vicenda.", "- A change made while the game was running, or an NPC or car that was already on its way when the game was saved. The game needs a full restart to pick up new downloads.": "- Una modifica fatta mentre il gioco era aperto, o un PNG o un'auto già in arrivo quando il gioco è stato salvato. Il gioco va riavviato del tutto per prendere i nuovi download.", "HOW I WOULD LIKE YOU TO HELP": "COME VORREI CHE MI AIUTASSI", "1. List the most probable causes, most likely first, and say why.": "1. Elenca le cause più probabili, la più probabile per prima, e spiega perché.", "2. Give me step by step checks I can do, in plain language.": "2. Dammi controlli passo passo che posso fare, con parole semplici.", "3. If any details above are missing or you need more information, ask me up to three short questions first.": "3. Se manca qualche dettaglio qui sopra o ti servono più informazioni, fammi prima fino a tre domande brevi.", "4. If a screenshot would help, ask me for one.": "4. Se uno screenshot può aiutare, chiedimelo.", "5. Do not tell me to delete files. Suggest moving a file out of Downloads to test, so I can put it back.": "5. Non dirmi di cancellare file. Suggerisci di togliere un file da Downloads per provare, così posso rimetterlo.", "Mods you take out for testing go to:": "Le mod che togli per i test finiscono in:", "Browse...": "Sfoglia...", "Use the default folder": "Usa la cartella predefinita", "Paste a path": "Incolla un percorso", "Scan again": "Scansiona di nuovo", "Scanning...": "Scansione in corso...", "Paste a folder path, for example D:\\Sims Stuff": "Incolla il percorso di una cartella, per esempio D:\\Roba Sims", "Use this folder": "Usa questa cartella", "Waiting in your test folder:": "In attesa nella tua cartella di test:", "These files are out of the game for now. Put one back to return it to its original folder in Downloads.": "Questi file sono fuori dal gioco per ora. Rimettine uno per riportarlo nella sua cartella originale in Downloads.", "The \"Take out for testing\" buttons appear when you open the report by running Grim Sweeper, and work while its window stays open.": "I pulsanti \"Togli per i test\" compaiono quando apri il rapporto avviando Grim Sweeper, e funzionano finché la sua finestra resta aperta.", "Grim Sweeper is closed. Run it again to move files.": "Grim Sweeper è chiuso. Riaprilo per spostare i file.", "Take out for testing": "Togli per i test", "Put back in Downloads": "Rimetti in Downloads", "Out for testing": "Fuori per i test", "Something went wrong.": "Qualcosa è andato storto.", "Back to the default folder.": "Di nuovo la cartella predefinita.", "A folder window is opening. It may appear behind this browser window.": "Si sta aprendo una finestra per scegliere la cartella. Potrebbe comparire dietro questa finestra del browser.", "No folder picked, nothing changed.": "Nessuna cartella scelta, non è cambiato niente.", "Paste a folder path first.": "Prima incolla il percorso di una cartella.", "Nothing left to take out here.": "Qui non c'è più niente da togliere.", "Nothing here is out for testing.": "Niente qui è fuori per i test.", "Take out all in this section": "Togli tutto in questa sezione", "Take out all in this group": "Togli tutto in questo gruppo", "Put all back": "Rimetti tutto", "Keep one of each, take out the rest": "Tieni uno per tipo, togli il resto", "Keep the last one, take out the rest": "Tieni l'ultimo, togli il resto", "Nothing to do: every group here already has just one copy in Downloads.": "Niente da fare: ogni gruppo qui ha già una sola copia in Downloads.", "Nothing to do: every ID here already has just one file in Downloads.": "Niente da fare: ogni ID qui ha già un solo file in Downloads.", "last folder": "ultima cartella", "Move out": "Togli", "Put back": "Rimetti", "Moved out": "Tolto", "All moved out": "Tutto tolto", "Unzipped": "Estratto", "Unzipping...": "Estrazione...", "Unzip here": "Estrai qui", "All unzipped": "Tutto estratto", "Done. Press \"Scan again\" to check the new files.": "Fatto. Premi \"Scansiona di nuovo\" per controllare i nuovi file.", "Install with Clean Installer": "Installa con Clean Installer", "Put away": "Messo via", "Installed": "Installato", "Waiting for the Clean Installer window...": "In attesa della finestra del Clean Installer...", "If Windows asks for permission to open the Clean Installer, choose Yes.": "Se Windows chiede il permesso di aprire il Clean Installer, scegli Sì.", "The Clean Installer closed right away and nothing new appeared.": "Il Clean Installer si è chiuso subito e non è comparso niente di nuovo.", "Nothing new appeared in Downloads, Teleport, LotCatalog or SavedSims, so the pack stays here.": "Non è comparso niente di nuovo in Downloads, Teleport, LotCatalog o SavedSims, quindi il pack resta qui.", "If you did install it, use \"Put the pack away\".": "Se l'hai installato comunque, usa \"Metti via il pack\".", "Put the pack away": "Metti via il pack", "Sims2Pack Clean Installer:": "Sims2Pack Clean Installer:", "Not found": "Non trovato", "Change folder": "Cambia cartella", "Paste the Clean Installer folder, for example D:\\Sims 2 Clean Installer": "Incolla la cartella del Clean Installer, per esempio D:\\Sims 2 Clean Installer", "wrong host": "host sbagliato", "this report is out of date, close it and run Grim Sweeper again": "questo rapporto non è aggiornato, chiudilo e riavvia Grim Sweeper", "wrong method": "metodo sbagliato", "bad request": "richiesta non valida", "empty path": "percorso vuoto", "not a relative path": "non è un percorso relativo", "not a path inside the folder": "non è un percorso dentro la cartella", "only .package files can be moved": "si possono spostare solo file .package", "the file is no longer there": "il file non c'è più", "that is not a normal file": "questo non è un file normale", "a file with this name is already in the other folder, nothing was moved": "c'è già un file con questo nome nell'altra cartella, non è stato spostato niente", "a file with this name is already in Grimsweeper_empty, nothing was moved": "c'è già un file con questo nome in Grimsweeper_empty, non è stato spostato niente", "a file with this name is already in Downloads, nothing was moved": "c'è già un file con questo nome in Downloads, non è stato spostato niente", "the copy did not match the original": "la copia non corrispondeva all'originale", "no folder chosen": "nessuna cartella scelta", "that is not a full folder path": "questo non è il percorso completo di una cartella", "that folder does not exist": "questa cartella non esiste", "that folder is inside Downloads, so the game would still load the mods. Pick a folder outside Downloads": "questa cartella è dentro Downloads, quindi il gioco caricherebbe ancora le mod. Scegli una cartella fuori da Downloads", "that folder contains your Downloads folder. Pick a different one": "questa cartella contiene la tua cartella Downloads. Scegline un'altra", "I could not open the folder window here. Paste the folder path below.": "Non sono riuscito ad aprire la finestra delle cartelle qui. Incolla qui sotto il percorso della cartella.", "the archive is no longer there": "l'archivio non c'è più", "only .zip, .rar and .7z files can be unpacked here": "qui si possono estrarre solo file .zip, .rar e .7z", "the archive is empty, so nothing was unpacked and it stays where it is": "l'archivio è vuoto, quindi non è stato estratto niente e resta dov'è", "the archive is too large": "l'archivio è troppo grande", "only .Sims2Pack files can be installed here": "qui si possono installare solo file .Sims2Pack", "the Sims2Pack Clean Installer only runs on Windows": "il Sims2Pack Clean Installer funziona solo su Windows", "I could not find the Sims2Pack Clean Installer. Set its folder under \"Not installed yet\"": "Non ho trovato il Sims2Pack Clean Installer. Indica la sua cartella in \"Non ancora installati\"", "Windows asked for permission to open the Clean Installer and the answer was No, so nothing was installed": "Windows ha chiesto il permesso di aprire il Clean Installer e la risposta è stata No, quindi non è stato installato niente", "the Clean Installer needs administrator permission and I could not open it that way. Try running Grim Sweeper itself as administrator (right click, Run as administrator)": "il Clean Installer ha bisogno dei permessi di amministratore e non sono riuscito ad aprirlo così. Prova ad avviare Grim Sweeper stesso come amministratore (clic destro, Esegui come amministratore)", "the pack is no longer there": "il pack non c'è più", "the Clean Installer stayed open for more than 30 minutes, so I stopped waiting. Nothing was moved": "il Clean Installer è rimasto aperto per più di 30 minuti, quindi ho smesso di aspettare. Non è stato spostato niente", "a Clean Installer window is already open. Finish with that one first": "c'è già una finestra del Clean Installer aperta. Finisci prima con quella", "not a package file (missing DBPF signature)": "non è un file package (manca la firma DBPF)", "file is cut short (index points past the end of the file)": "il file è incompleto (l'indice punta oltre la fine del file)", "file is empty (0 bytes)": "il file è vuoto (0 byte)", "Close Grim Sweeper": "Chiudi Grim Sweeper", "Grim Sweeper is closed. You can close this tab now.": "Grim Sweeper è chiuso. Ora puoi chiudere questa scheda."}};
if(lang==='en'||!ALL[lang]){document.documentElement.classList.remove('gs-wait');return}
var D=ALL[lang],D2={},MONS={"es": "ene feb mar abr may jun jul ago sep oct nov dic", "pt": "jan fev mar abr mai jun jul ago set out nov dez", "fr": "janv. févr. mars avr. mai juin juil. août sept. oct. nov. déc.", "de": "Jan. Feb. März Apr. Mai Juni Juli Aug. Sept. Okt. Nov. Dez.", "it": "gen feb mar apr mag giu lug ago set ott nov dic"},MON={};
var EN=['Jan','Feb','Mar','Apr','May','Jun','Jul','Aug','Sep','Oct','Nov','Dec'];
EN.forEach(function(m,i){MON[m]=(MONS[lang]||'').split(' ')[i]||m});
function lf(s){return s.charAt(0).toLowerCase()+s.slice(1)}
function nk(s){return lf(s).replace(/\.$/,'')}
Object.keys(D).forEach(function(k){D2[nk(k)]=D[k]});
function one(n){n=+n;return (lang==='fr'||lang==='pt')?n<2:n===1}
function each(s){return s.split(', ').map(function(x){return tr(x)}).join(', ')}
function splitTop(s){var d=0;for(var i=0;i<s.length;i++){var c=s.charAt(i);if(c==='{')d++;else if(c==='}')d--;else if(c==='|'&&!d)return[s.slice(0,i),s.slice(i+1)]}return[s,s]}
function part(s,m){var x,g;
if((x=s.match(/^([?!])(\d):([\s\S]*)$/))){g=m[+x[2]];var has=g!=null&&g!=='';return (x[1]==='?'?has:!has)?render(x[3],m):''}
if((x=s.match(/^(\d):([\s\S]*)$/))){var p=splitTop(x[2]);return render(one(m[+x[1]])?p[0]:p[1],m)}
if((x=s.match(/^t(\d)$/)))return tr(m[+x[1]]||'');
if((x=s.match(/^e(\d)$/)))return each(m[+x[1]]||'');
if((x=s.match(/^M(\d)$/)))return MON[m[+x[1]]]||m[+x[1]];
if(/^\d$/.test(s))return m[+s]==null?'':m[+s];
return '{'+s+'}'}
function render(t,m){var out='',i=0;while(i<t.length){var c=t.charAt(i);if(c!=='{'){out+=c;i++;continue}
var d=1,j=i+1;while(j<t.length&&d){var cj=t.charAt(j);if(cj==='{')d++;else if(cj==='}')d--;j++}
out+=part(t.slice(i+1,j-1),m);i=j}return out}
var RAW=[[/^Checked on (\d+) (\w+) (\d+), (\S+) in (.+?)\. The scan itself changes nothing\.$/,{"es": "Revisado el {1} {M2} {3}, {4} en {5}. El escaneo por sí solo no cambia nada.", "pt": "Verificado em {1} {M2} {3}, {4}, em {5}. A verificação em si não muda nada.", "fr": "Vérifié le {1} {M2} {3}, {4}, en {5}. L'analyse elle-même ne modifie rien.", "de": "Geprüft am {1}. {M2} {3}, {4}, in {5}. Die Prüfung selbst ändert nichts.", "it": "Controllato il {1} {M2} {3}, {4}, in {5}. La scansione di per sé non cambia nulla."}],
[/^(\d+) of (\d+) reviewed$/,{"es": "{1} de {2} revisados", "pt": "{1} de {2} revisados", "fr": "{1} sur {2} vérifiés", "de": "{1} von {2} geprüft", "it": "{1} su {2} controllati"}],
[/^(\d+) reviewed, (\d+) to go$/,{"es": "{1} {1:revisado|revisados}, {2:falta|faltan} {2}", "pt": "{1} {1:revisado|revisados}, {2:falta|faltam} {2}", "fr": "{1} {1:vérifié|vérifiés}, {2:reste|restent} {2}", "de": "{1} geprüft, {2} offen", "it": "{1} {1:controllato|controllati}, {2:manca|mancano} {2}"}],
[/^And (\d+) more not shown\.$/,{"es": "Y {1} más que no se muestran.", "pt": "E mais {1} que não são mostrados.", "fr": "Et {1} de plus, non affichés.", "de": "Und {1} weitere, nicht angezeigt.", "it": "E altri {1} non mostrati."}],
[/^And (\d+) more groups not shown\.$/,{"es": "Y {1} grupos más que no se muestran.", "pt": "E mais {1} grupos que não são mostrados.", "fr": "Et {1} groupes de plus, non affichés.", "de": "Und {1} weitere Gruppen, nicht angezeigt.", "it": "E altri {1} gruppi non mostrati."}],
[/^And (\d+) more shared pieces\.$/,{"es": "Y {1} piezas compartidas más.", "pt": "E mais {1} peças compartilhadas.", "fr": "Et {1} éléments partagés de plus.", "de": "Und {1} weitere gemeinsame Teile.", "it": "E altri {1} pezzi condivisi."}],
[/^(\d+) files share (\d+) pieces?$/,{"es": "{1} archivos comparten {2} {2:pieza|piezas}", "pt": "{1} arquivos compartilham {2} {2:peça|peças}", "fr": "{1} fichiers partagent {2} {2:élément|éléments}", "de": "{1} Dateien teilen {2} {2:Teil|Teile}", "it": "{1} file condividono {2} {2:pezzo|pezzi}"}],
[/^(\d+) different$/,{"es": "{1} {1:distinta|distintas}", "pt": "{1} {1:diferente|diferentes}", "fr": "{1} {1:différent|différents}", "de": "{1} unterschiedlich", "it": "{1} {1:diverso|diversi}"}],
[/^These files are exact copies of each other under different names or in different folders\.( Removing the extras would free about (.+)\.)?$/,{"es": "Estos archivos son copias exactas entre sí, con nombres distintos o en carpetas distintas.{?1: Quitar las de más liberaría unos {2}.}", "pt": "Estes arquivos são cópias exatas uns dos outros, com nomes diferentes ou em pastas diferentes.{?1: Remover as extras liberaria cerca de {2}.}", "fr": "Ces fichiers sont des copies exactes les uns des autres, sous des noms différents ou dans des dossiers différents.{?1: Supprimer les copies en trop libérerait environ {2}.}", "de": "Diese Dateien sind exakte Kopien voneinander, unter anderen Namen oder in anderen Ordnern.{?1: Die überzähligen zu entfernen würde etwa {2} freigeben.}", "it": "Questi file sono copie esatte l'uno dell'altro, con nomi diversi o in cartelle diverse.{?1: Rimuovere quelle in più libererebbe circa {2}.}"}],
[/^(\d+) copies, (.+) each$/,{"es": "{1} copias, {2} cada una", "pt": "{1} cópias, {2} cada", "fr": "{1} copies, {2} chacune", "de": "{1} Kopien, je {2}", "it": "{1} copie, {2} ciascuna"}],
[/^Only the package header, with 0 items inside \((.+)\)\. The game loads nothing from it\.$/,{"es": "Solo tiene el encabezado del package, con 0 elementos adentro ({1}). El juego no carga nada de él.", "pt": "Só tem o cabeçalho do package, com 0 itens dentro ({1}). O jogo não carrega nada dele.", "fr": "Seulement l'en-tête du package, avec 0 élément à l'intérieur ({1}). Le jeu n'en charge rien.", "de": "Nur der Package-Header, mit 0 Einträgen darin ({1}). Das Spiel lädt nichts daraus.", "it": "Solo l'intestazione del package, con 0 elementi dentro ({1}). Il gioco non ne carica nulla."}],
[/^Holds only a compression list and no real content \((.+)\)\. The game loads nothing from it\.$/,{"es": "Solo tiene una lista de compresión y nada de contenido real ({1}). El juego no carga nada de él.", "pt": "Só tem uma lista de compressão e nenhum conteúdo real ({1}). O jogo não carrega nada dele.", "fr": "Contient seulement une liste de compression et aucun vrai contenu ({1}). Le jeu n'en charge rien.", "de": "Enthält nur eine Komprimierungsliste und keinen echten Inhalt ({1}). Das Spiel lädt nichts daraus.", "it": "Contiene solo un elenco di compressione e nessun contenuto reale ({1}). Il gioco non ne carica nulla."}],
[/^package is for a different game \(DBPF version (\S+), The Sims 2 uses 1\.x\)$/,{"es": "el package es para otro juego (versión DBPF {1}, Los Sims 2 usan 1.x)", "pt": "o package é de outro jogo (versão DBPF {1}, o The Sims 2 usa 1.x)", "fr": "le package est pour un autre jeu (version DBPF {1}, Les Sims 2 utilisent 1.x)", "de": "das Package ist für ein anderes Spiel (DBPF-Version {1}, Die Sims 2 nutzt 1.x)", "it": "il package è per un altro gioco (versione DBPF {1}, The Sims 2 usa la 1.x)"}],
[/^(\d+) of (\d+) resources point past the end of the file, the download was probably cut short$/,{"es": "{1} de {2} recursos apuntan más allá del final del archivo, probablemente la descarga quedó incompleta", "pt": "{1} de {2} recursos apontam para além do fim do arquivo, o download provavelmente foi interrompido", "fr": "{1} ressources sur {2} pointent au-delà de la fin du fichier, le téléchargement a probablement été interrompu", "de": "{1} von {2} Ressourcen zeigen über das Dateiende hinaus, der Download wurde wohl abgebrochen", "it": "{1} risorse su {2} puntano oltre la fine del file, probabilmente il download si è interrotto"}],
[/^Other files the game ignores: (.*)\. Read me files and pictures are fine to keep\.$/,{"es": "Otros archivos que el juego ignora: {1}. Los archivos léeme y las imágenes se pueden quedar sin problema.", "pt": "Outros arquivos que o jogo ignora: {1}. Arquivos leia-me e imagens podem ficar sem problema.", "fr": "Autres fichiers ignorés par le jeu : {1}. Les fichiers lisez-moi et les images peuvent rester.", "de": "Andere Dateien, die das Spiel ignoriert: {1}. Liesmich-Dateien und Bilder können bleiben.", "it": "Altri file che il gioco ignora: {1}. I file leggimi e le immagini possono restare."}],
[/^(\((\d+) groups?\))?\. Clothes, hair, skins and make up have no object ID, so they never appear here: their same named copies are in$/,{"es": "{?1:({2} {2:grupo|grupos})}. La ropa, el pelo, las pieles y el maquillaje no tienen ID de objeto, así que nunca aparecen aquí: sus copias con el mismo nombre están en", "pt": "{?1:({2} {2:grupo|grupos})}. Roupas, cabelos, peles e maquiagem não têm ID de objeto, então nunca aparecem aqui: as cópias com o mesmo nome estão em", "fr": "{?1:({2} {2:groupe|groupes})}. Les vêtements, cheveux, peaux et maquillages n'ont pas d'ID d'objet, ils n'apparaissent donc jamais ici : leurs copies du même nom sont dans", "de": "{?1:({2} {2:Gruppe|Gruppen})}. Kleidung, Haare, Hauttöne und Make-up haben keine Objekt-ID und erscheinen daher nie hier: ihre gleichnamigen Kopien stehen unter", "it": "{?1:({2} {2:gruppo|gruppi})}. Vestiti, capelli, carnagioni e trucco non hanno un ID oggetto, quindi non compaiono mai qui: le loro copie con lo stesso nome sono in"}],
[/^Made with Grim Sweeper (\S+)\. \"Loads last\" follows the usual rule that the game reads Downloads in alphabetical order, with loose files in a folder read after its subfolders\. Treat it as a strong hint\.$/,{"es": "Hecho con Grim Sweeper {1}. \"Carga al final\" sigue la regla habitual de que el juego lee Downloads en orden alfabético, y los archivos sueltos de una carpeta se leen después de sus subcarpetas. Tómalo como una pista fuerte.", "pt": "Feito com Grim Sweeper {1}. \"Carrega por último\" segue a regra comum de que o jogo lê o Downloads em ordem alfabética, com os arquivos soltos de uma pasta lidos depois das subpastas. Considere uma pista forte.", "fr": "Fait avec Grim Sweeper {1}. « Chargé en dernier » suit la règle habituelle : le jeu lit Downloads par ordre alphabétique, et les fichiers isolés d'un dossier sont lus après ses sous-dossiers. Prenez-le comme un indice fort.", "de": "Erstellt mit Grim Sweeper {1}. „Lädt zuletzt“ folgt der üblichen Regel, dass das Spiel Downloads alphabetisch liest und lose Dateien eines Ordners nach seinen Unterordnern. Sieh es als starken Hinweis.", "it": "Creato con Grim Sweeper {1}. \"Carica per ultimo\" segue la regola comune per cui il gioco legge Downloads in ordine alfabetico, con i file sciolti di una cartella letti dopo le sue sottocartelle. Consideralo un indizio forte."}],
[/^The game cannot read this file \((.+)\)\.$/,{"es": "El juego no puede leer este archivo ({t1}).", "pt": "O jogo não consegue ler este arquivo ({t1}).", "fr": "Le jeu ne peut pas lire ce fichier ({t1}).", "de": "Das Spiel kann diese Datei nicht lesen ({t1}).", "it": "Il gioco non riesce a leggere questo file ({t1})."}],
[/^with the (\d+) matching files?\. The cause is probably something the scan cannot see\. Check the list further down\.$/,{"es": "en {1:el archivo que coincide|los {1} archivos que coinciden}. La causa probablemente es algo que el escaneo no puede ver. Revisa la lista de abajo.", "pt": "{1:no arquivo correspondente|nos {1} arquivos correspondentes}. A causa provavelmente é algo que a verificação não consegue ver. Veja a lista mais abaixo.", "fr": "{1:dans le fichier correspondant|dans les {1} fichiers correspondants}. La cause est probablement quelque chose que l'analyse ne peut pas voir. Voir la liste plus bas.", "de": "{1:in der passenden Datei|in den {1} passenden Dateien}. Die Ursache ist wohl etwas, das die Prüfung nicht sehen kann. Sieh dir die Liste weiter unten an.", "it": "{1:nel file corrispondente|nei {1} file corrispondenti}. La causa è probabilmente qualcosa che la scansione non può vedere. Controlla l'elenco più sotto."}],
[/^Show in \"(.+)\"$/,{"es": "Ver en \"{t1}\"", "pt": "Ver em \"{t1}\"", "fr": "Voir dans « {t1} »", "de": "In „{t1}“ anzeigen", "it": "Mostra in \"{t1}\""}],
[/^And (\d+) more findings on matching files\.$/,{"es": "Y {1} hallazgos más en archivos que coinciden.", "pt": "E mais {1} resultados em arquivos correspondentes.", "fr": "Et {1} constats de plus sur les fichiers correspondants.", "de": "Und {1} weitere Befunde bei passenden Dateien.", "it": "E altri {1} risultati sui file corrispondenti."}],
[/^Files that match your description \((\d+)\)$/,{"es": "Archivos que coinciden con tu descripción ({1})", "pt": "Arquivos que correspondem à sua descrição ({1})", "fr": "Fichiers correspondant à votre description ({1})", "de": "Dateien, die zu deiner Beschreibung passen ({1})", "it": "File che corrispondono alla tua descrizione ({1})"}],
[/^(\d+) findings?$/,{"es": "{1} {1:hallazgo|hallazgos}", "pt": "{1} {1:resultado|resultados}", "fr": "{1} {1:constat|constats}", "de": "{1} {1:Befund|Befunde}", "it": "{1} {1:risultato|risultati}"}],
[/^And (\d+) more\. Add another word to narrow it down\.$/,{"es": "Y {1} más. Agrega otra palabra para acotar la búsqueda.", "pt": "E mais {1}. Adicione outra palavra para restringir.", "fr": "Et {1} de plus. Ajoutez un autre mot pour affiner.", "de": "Und {1} weitere. Füge ein weiteres Wort hinzu, um einzugrenzen.", "it": "E altri {1}. Aggiungi un'altra parola per restringere."}],
[/^No file matched all of your words, so these match (\d+) of (\d+)\.$/,{"es": "Ningún archivo coincidió con todas tus palabras, así que estos coinciden con {1} de {2}.", "pt": "Nenhum arquivo correspondeu a todas as suas palavras, então estes correspondem a {1} de {2}.", "fr": "Aucun fichier ne correspond à tous vos mots, ceux-ci en ont donc {1} sur {2}.", "de": "Keine Datei passte zu allen deinen Wörtern, diese passen zu {1} von {2}.", "it": "Nessun file corrisponde a tutte le tue parole, quindi questi ne corrispondono {1} su {2}."}],
[/^File: (.*)$/,{"es": "Archivo: {1}", "pt": "Arquivo: {1}", "fr": "Fichier : {1}", "de": "Datei: {1}", "it": "File: {1}"}],
[/^Other: (.*)$/,{"es": "Otros: {1}", "pt": "Outros: {1}", "fr": "Autres : {1}", "de": "Andere: {1}", "it": "Altri: {1}"}],
[/^No file matched the words: (.*)$/,{"es": "Ningún archivo coincidió con las palabras: {1}", "pt": "Nenhum arquivo correspondeu às palavras: {1}", "fr": "Aucun fichier ne correspond aux mots : {1}", "de": "Keine Datei passte zu den Wörtern: {1}", "it": "Nessun file corrisponde alle parole: {1}"}],
["FILELINE"],
[/^(\d+) items? inside$/,{"es": "{1} {1:elemento adentro|elementos adentro}", "pt": "{1} {1:item dentro|itens dentro}", "fr": "{1} {1:élément à l'intérieur|éléments à l'intérieur}", "de": "{1} {1:Eintrag|Einträge} darin", "it": "{1} {1:elemento|elementi} dentro"}],
[/^objects inside \(with their IDs\): (.*)$/,{"es": "objetos adentro (con sus IDs): {1}", "pt": "objetos dentro (com seus IDs): {1}", "fr": "objets à l'intérieur (avec leurs ID) : {1}", "de": "Objekte darin (mit ihren IDs): {1}", "it": "oggetti dentro (con i loro ID): {1}"}],
[/^model it uses: (.*)$/,{"es": "modelo que usa: {1}", "pt": "modelo que usa: {1}", "fr": "modèle utilisé : {1}", "de": "verwendetes Modell: {1}", "it": "modello usato: {1}"}],
[/^- and (\d+) more$/,{"es": "- y {1} más", "pt": "- e mais {1}", "fr": "- et {1} de plus", "de": "- und {1} weitere", "it": "- e altri {1}"}],
[/^- Package files: (.*)$/,{"es": "- Archivos package: {1}", "pt": "- Arquivos package: {1}", "fr": "- Fichiers package : {1}", "de": "- Package-Dateien: {1}", "it": "- File package: {1}"}],
[/^(\d+) conflicts? with other files found\.$/,{"es": "{1} {1:conflicto|conflictos} con otros archivos.", "pt": "{1} {1:conflito|conflitos} com outros arquivos.", "fr": "{1} {1:conflit|conflits} avec d'autres fichiers.", "de": "{1} {1:Konflikt|Konflikte} mit anderen Dateien.", "it": "{1} {1:conflitto|conflitti} con altri file."}],
[/^(\d+) shared pieces? \((.*)\)(, (\d+) different|, all identical)$/,{"es": "{1} {1:pieza compartida|piezas compartidas} ({2}){?4:, {4} {4:distinta|distintas}}{!4:, todas idénticas}", "pt": "{1} {1:peça compartilhada|peças compartilhadas} ({2}){?4:, {4} {4:diferente|diferentes}}{!4:, todas idênticas}", "fr": "{1} {1:élément partagé|éléments partagés} ({2}){?4:, {4} {4:différent|différents}}{!4:, tous identiques}", "de": "{1} gemeinsame{1:s Teil| Teile} ({2}){?4:, {4} unterschiedlich}{!4:, alle identisch}", "it": "{1} {1:pezzo condiviso|pezzi condivisi} ({2}){?4:, {4} {4:diverso|diversi}}{!4:, tutti identici}"}],
[/^Such as: (.*)$/,{"es": "Por ejemplo: {1}", "pt": "Por exemplo: {1}", "fr": "Par exemple : {1}", "de": "Zum Beispiel: {1}", "it": "Per esempio: {1}"}],
[/^(\d+) files match\. Pick one, or type more of the name:$/,{"es": "Coinciden {1} archivos. Elige uno o escribe más del nombre:", "pt": "{1} arquivos correspondem. Escolha um ou digite mais do nome:", "fr": "{1} fichiers correspondent. Choisissez-en un ou tapez davantage du nom :", "de": "{1} Dateien passen. Wähle eine aus oder tippe mehr vom Namen:", "it": "{1} file corrispondono. Scegline uno o scrivi più del nome:"}],
[/^And (\d+) more\.$/,{"es": "Y {1} más.", "pt": "E mais {1}.", "fr": "Et {1} de plus.", "de": "Und {1} weitere.", "it": "E altri {1}."}],
[/^Done\. I keep the mods in a folder named \"(.+)\" inside the one you picked\.$/,{"es": "Listo. Guardo los mods en una carpeta llamada \"{1}\" dentro de la que elegiste.", "pt": "Pronto. Guardo os mods numa pasta chamada \"{1}\" dentro da que você escolheu.", "fr": "C'est fait. Je range les mods dans un dossier nommé « {1} » à l'intérieur de celui que vous avez choisi.", "de": "Fertig. Ich lege die Mods in einen Ordner namens „{1}“ in dem von dir gewählten.", "it": "Fatto. Tengo le mod in una cartella chiamata \"{1}\" dentro quella che hai scelto."}],
[/^(\d+) taken out for testing\.( (\d+) could not be moved: (.*))?$/,{"es": "{1} {1:sacado|sacados} para pruebas.{?2: {3} no se {3:pudo|pudieron} mover: {t4}}", "pt": "{1} {1:retirado|retirados} para teste.{?2: {3} não {3:pôde|puderam} ser {3:movido|movidos}: {t4}}", "fr": "{1} {1:retiré|retirés} pour test.{?2: {3} n'{3:a|ont} pas pu être {3:déplacé|déplacés} : {t4}}", "de": "{1} zum Testen herausgenommen.{?2: {3} {3:konnte|konnten} nicht verschoben werden: {t4}}", "it": "{1} {1:tolto|tolti} per i test.{?2: {3} non {3:è stato spostato|sono stati spostati}: {t4}}"}],
[/^(\d+) put back in Downloads\.( (\d+) could not be moved: (.*))?$/,{"es": "{1} {1:regresado|regresados} a Downloads.{?2: {3} no se {3:pudo|pudieron} mover: {t4}}", "pt": "{1} {1:devolvido|devolvidos} ao Downloads.{?2: {3} não {3:pôde|puderam} ser {3:movido|movidos}: {t4}}", "fr": "{1} {1:remis|remis} dans Downloads.{?2: {3} n'{3:a|ont} pas pu être {3:déplacé|déplacés} : {t4}}", "de": "{1} zurück in Downloads.{?2: {3} {3:konnte|konnten} nicht verschoben werden: {t4}}", "it": "{1} {1:rimesso|rimessi} in Downloads.{?2: {3} non {3:è stato spostato|sono stati spostati}: {t4}}"}],
[/^Taking out (\d+) of (\d+)\.\.\.$/,{"es": "Sacando {1} de {2}...", "pt": "Retirando {1} de {2}...", "fr": "Retrait {1} sur {2}...", "de": "Nehme {1} von {2} heraus...", "it": "Tolgo {1} di {2}..."}],
[/^Putting back (\d+) of (\d+)\.\.\.$/,{"es": "Regresando {1} de {2}...", "pt": "Devolvendo {1} de {2}...", "fr": "Remise {1} sur {2}...", "de": "Lege {1} von {2} zurück...", "it": "Rimetto {1} di {2}..."}],
[/^Take (\d+) files? out of Downloads for testing\? You can put them back at any time\.$/,{"es": "¿Sacar {1} {1:archivo|archivos} de Downloads para pruebas? Puedes regresarlos cuando quieras.", "pt": "Retirar {1} {1:arquivo|arquivos} do Downloads para teste? Você pode devolvê-los quando quiser.", "fr": "Retirer {1} {1:fichier|fichiers} de Downloads pour test ? Vous pourrez les remettre à tout moment.", "de": "{1} {1:Datei|Dateien} zum Testen aus Downloads herausnehmen? Du kannst sie jederzeit zurücklegen.", "it": "Togliere {1} file da Downloads per i test? Puoi rimetterli quando vuoi."}],
[/^Take (\d+) files? out for testing and leave one copy of each file in Downloads \(the one in the last folder\)\? You can put them back at any time\.$/,{"es": "¿Sacar {1} {1:archivo|archivos} para pruebas y dejar una copia de cada archivo en Downloads (el de la última carpeta)? Puedes regresarlos cuando quieras.", "pt": "Retirar {1} {1:arquivo|arquivos} para teste e deixar uma cópia de cada arquivo no Downloads (a da última pasta)? Você pode devolvê-los quando quiser.", "fr": "Retirer {1} {1:fichier|fichiers} pour test et garder une copie de chaque fichier dans Downloads (celle du dernier dossier) ? Vous pourrez les remettre à tout moment.", "de": "{1} {1:Datei|Dateien} zum Testen herausnehmen und eine Kopie jeder Datei in Downloads lassen (die im letzten Ordner)? Du kannst sie jederzeit zurücklegen.", "it": "Togliere {1} file per i test e lasciare una copia di ogni file in Downloads (quella nell'ultima cartella)? Puoi rimetterli quando vuoi."}],
[/^Take (\d+) files? out for testing and leave one file per ID in Downloads \(the one in the last folder\)\? You can put them back at any time\.$/,{"es": "¿Sacar {1} {1:archivo|archivos} para pruebas y dejar un archivo por ID en Downloads (el de la última carpeta)? Puedes regresarlos cuando quieras.", "pt": "Retirar {1} {1:arquivo|arquivos} para teste e deixar um arquivo por ID no Downloads (o da última pasta)? Você pode devolvê-los quando quiser.", "fr": "Retirer {1} {1:fichier|fichiers} pour test et garder un fichier par ID dans Downloads (celui du dernier dossier) ? Vous pourrez les remettre à tout moment.", "de": "{1} {1:Datei|Dateien} zum Testen herausnehmen und eine Datei pro ID in Downloads lassen (die im letzten Ordner)? Du kannst sie jederzeit zurücklegen.", "it": "Togliere {1} file per i test e lasciare un file per ID in Downloads (quello nell'ultima cartella)? Puoi rimetterli quando vuoi."}],
[/^Now in (.+)\.$/,{"es": "Ahora en {1}.", "pt": "Agora em {1}.", "fr": "Maintenant dans {1}.", "de": "Jetzt in {1}.", "it": "Ora in {1}."}],
[/^Move all out \((\d+)\)$/,{"es": "Sacar todo ({1})", "pt": "Retirar tudo ({1})", "fr": "Tout retirer ({1})", "de": "Alle herausnehmen ({1})", "it": "Togli tutto ({1})"}],
[/^Move (\d+) empty packages? out of Downloads into the Grimsweeper_empty folder\? They keep their folders, and you can put them back at any time\.$/,{"es": "¿Sacar {1} {1:package vacío|packages vacíos} de Downloads a la carpeta Grimsweeper_empty? Conservan sus carpetas y puedes regresarlos cuando quieras.", "pt": "Retirar {1} {1:package vazio|packages vazios} do Downloads para a pasta Grimsweeper_empty? Eles mantêm suas pastas e você pode devolvê-los quando quiser.", "fr": "Retirer {1} {1:package vide|packages vides} de Downloads vers le dossier Grimsweeper_empty ? Ils gardent leurs dossiers et vous pourrez les remettre à tout moment.", "de": "{1} {1:leeres Package|leere Packages} aus Downloads in den Ordner Grimsweeper_empty verschieben? Sie behalten ihre Ordner, und du kannst sie jederzeit zurücklegen.", "it": "Spostare {1} {1:package vuoto|package vuoti} da Downloads alla cartella Grimsweeper_empty? Mantengono le loro cartelle e puoi rimetterli quando vuoi."}],
[/^Moving (\d+) of (\d+)\.\.\.$/,{"es": "Moviendo {1} de {2}...", "pt": "Movendo {1} de {2}...", "fr": "Déplacement {1} sur {2}...", "de": "Verschiebe {1} von {2}...", "it": "Sposto {1} di {2}..."}],
[/^(\d+) moved out(, (\d+) could not be moved \(see the message under each one\))?\.$/,{"es": "{1} {1:sacado|sacados}{?2:, {3} no se {3:pudo|pudieron} mover (mira el mensaje debajo de cada uno)}.", "pt": "{1} {1:retirado|retirados}{?2:, {3} não {3:pôde|puderam} ser {3:movido|movidos} (veja a mensagem abaixo de cada um)}.", "fr": "{1} {1:retiré|retirés}{?2:, {3} n'{3:a|ont} pas pu être {3:déplacé|déplacés} (voir le message sous chacun)}.", "de": "{1} herausgenommen{?2:, {3} {3:konnte|konnten} nicht verschoben werden (siehe die Meldung unter jedem Eintrag)}.", "it": "{1} {1:tolto|tolti}{?2:, {3} non {3:è stato spostato|sono stati spostati} (vedi il messaggio sotto ciascuno)}."}],
[/^(\d+) files? added(, (\d+) already in Downloads and kept as (it was|they were)( \((.*)\))?)?\. Archive moved to (.+)\.$/,{"es": "{1} {1:archivo agregado|archivos agregados}{?2:, {3} {3:ya estaba en Downloads y se quedó como estaba|ya estaban en Downloads y se quedaron como estaban}{?5: ({6})}}. Comprimido movido a {7}.", "pt": "{1} {1:arquivo adicionado|arquivos adicionados}{?2:, {3} já {3:estava|estavam} no Downloads e {3:ficou como estava|ficaram como estavam}{?5: ({6})}}. Arquivo compactado movido para {7}.", "fr": "{1} {1:fichier ajouté|fichiers ajoutés}{?2:, {3} déjà dans Downloads et {3:laissé tel quel|laissés tels quels}{?5: ({6})}}. Archive déplacée vers {7}.", "de": "{1} {1:Datei|Dateien} hinzugefügt{?2:, {3} schon in Downloads und unverändert gelassen{?5: ({6})}}. Archiv verschoben nach {7}.", "it": "{1} {1:file aggiunto|file aggiunti}{?2:, {3} già in Downloads e {3:lasciato com'era|lasciati com'erano}{?5: ({6})}}. Archivio spostato in {7}."}],
[/^Unzip all \((\d+)\)$/,{"es": "Descomprimir todo ({1})", "pt": "Descompactar tudo ({1})", "fr": "Tout décompresser ({1})", "de": "Alle entpacken ({1})", "it": "Estrai tutto ({1})"}],
[/^Unzip (\d+) archives? where (it is|they are)\? Files you already have are never replaced, and each archive is moved to the Grimsweeper_rars folder afterwards\.$/,{"es": "¿Descomprimir {1} {1:archivo comprimido donde está|archivos comprimidos donde están}? Los archivos que ya tienes nunca se reemplazan, y cada comprimido se mueve después a la carpeta Grimsweeper_rars.", "pt": "Descompactar {1} {1:arquivo compactado onde ele está|arquivos compactados onde estão}? Arquivos que você já tem nunca são substituídos, e cada arquivo compactado é movido depois para a pasta Grimsweeper_rars.", "fr": "Décompresser {1} {1:archive à son emplacement|archives à leur emplacement} ? Les fichiers que vous avez déjà ne sont jamais remplacés, et chaque archive est ensuite déplacée dans le dossier Grimsweeper_rars.", "de": "{1} {1:Archiv|Archive} an Ort und Stelle entpacken? Vorhandene Dateien werden nie ersetzt, und jedes Archiv wird danach in den Ordner Grimsweeper_rars verschoben.", "it": "Estrarre {1} {1:archivio dove si trova|archivi dove si trovano}? I file che hai già non vengono mai sostituiti, e ogni archivio viene poi spostato nella cartella Grimsweeper_rars."}],
[/^Unzipping (\d+) of (\d+)\.\.\.$/,{"es": "Descomprimiendo {1} de {2}...", "pt": "Descompactando {1} de {2}...", "fr": "Décompression {1} sur {2}...", "de": "Entpacke {1} von {2}...", "it": "Estraggo {1} di {2}..."}],
[/^(\d+) unzipped(, (\d+) could not be unzipped \(see the message under each one\))?\. Press \"Scan again\" to check the new files\.$/,{"es": "{1} {1:descomprimido|descomprimidos}{?2:, {3} no se {3:pudo|pudieron} descomprimir (mira el mensaje debajo de cada uno)}. Presiona \"Escanear de nuevo\" para revisar los archivos nuevos.", "pt": "{1} {1:descompactado|descompactados}{?2:, {3} não {3:pôde|puderam} ser {3:descompactado|descompactados} (veja a mensagem abaixo de cada um)}. Clique em \"Verificar de novo\" para conferir os arquivos novos.", "fr": "{1} {1:décompressée|décompressées}{?2:, {3} n'{3:a|ont} pas pu être {3:décompressée|décompressées} (voir le message sous chacune)}. Cliquez sur « Analyser à nouveau » pour vérifier les nouveaux fichiers.", "de": "{1} entpackt{?2:, {3} {3:konnte|konnten} nicht entpackt werden (siehe die Meldung unter jedem Eintrag)}. Klicke auf „Erneut prüfen“, um die neuen Dateien zu prüfen.", "it": "{1} {1:estratto|estratti}{?2:, {3} non {3:è stato estratto|sono stati estratti} (vedi il messaggio sotto ciascuno)}. Premi \"Scansiona di nuovo\" per controllare i nuovi file."}],
[/^Pack moved to (.+)\.$/,{"es": "Pack movido a {1}.", "pt": "Pack movido para {1}.", "fr": "Pack déplacé vers {1}.", "de": "Pack verschoben nach {1}.", "it": "Pack spostato in {1}."}],
[/^(\d+) new files?(: (.*))?\. Pack moved to (.+)\.$/,{"es": "{1} {1:archivo nuevo|archivos nuevos}{?2:: {e3}}. Pack movido a {4}.", "pt": "{1} {1:arquivo novo|arquivos novos}{?2:: {e3}}. Pack movido para {4}.", "fr": "{1} {1:nouveau fichier|nouveaux fichiers}{?2: : {e3}}. Pack déplacé vers {4}.", "de": "{1} neue {1:Datei|Dateien}{?2:: {e3}}. Pack verschoben nach {4}.", "it": "{1} {1:file nuovo|file nuovi}{?2:: {e3}}. Pack spostato in {4}."}],
[/^(\d+) packages? moved next to where the pack was \((.*)\)$/,{"es": "{1} {1:package movido|packages movidos} junto a donde estaba el pack ({2})", "pt": "{1} {1:package movido|packages movidos} para junto de onde estava o pack ({2})", "fr": "{1} {1:package déplacé|packages déplacés} à côté de l'emplacement du pack ({2})", "de": "{1} {1:Package|Packages} neben den Ort des Packs verschoben ({2})", "it": "{1} package {1:spostato|spostati} accanto a dove si trovava il pack ({2})"}],
[/^(\d+) packages? left loose in Downloads$/,{"es": "{1} {1:package suelto|packages sueltos} en Downloads", "pt": "{1} {1:package solto|packages soltos} no Downloads", "fr": "{1} {1:package laissé|packages laissés} en vrac dans Downloads", "de": "{1} {1:Package|Packages} lose in Downloads gelassen", "it": "{1} package {1:lasciato sciolto|lasciati sciolti} in Downloads"}],
[/^(\d+) in (Teleport|LotCatalog|SavedSims)$/,{"es": "{1} en {2}", "pt": "{1} em {2}", "fr": "{1} dans {2}", "de": "{1} in {2}", "it": "{1} in {2}"}],
[/^could not move the file \((.*)\)\. Is the game or another program using it\?$/,{"es": "no se pudo mover el archivo ({1}). ¿El juego u otro programa lo está usando?", "pt": "não foi possível mover o arquivo ({1}). O jogo ou outro programa está usando?", "fr": "impossible de déplacer le fichier ({1}). Le jeu ou un autre programme l'utilise-t-il ?", "de": "die Datei konnte nicht verschoben werden ({1}). Nutzt das Spiel oder ein anderes Programm sie?", "it": "impossibile spostare il file ({1}). Il gioco o un altro programma lo sta usando?"}],
[/^(\d+) mod\(s\) are still waiting in the current folder\. Put them back first, then change the folder\.$/,{"es": "{1} {1:mod sigue esperando|mods siguen esperando} en la carpeta actual. Primero regrésalos y luego cambia la carpeta.", "pt": "{1} {1:mod ainda está esperando|mods ainda estão esperando} na pasta atual. Devolva-os primeiro e depois mude a pasta.", "fr": "{1} {1:mod attend encore|mods attendent encore} dans le dossier actuel. Remettez-les d'abord, puis changez de dossier.", "de": "{1} {1:Mod wartet|Mods warten} noch im aktuellen Ordner. Lege sie zuerst zurück und ändere dann den Ordner.", "it": "{1} {1:mod è ancora in attesa|mod sono ancora in attesa} nella cartella attuale. Rimettile prima e poi cambia cartella."}],
[/^could not unpack this zip \((.*)\)\. It may be damaged, download it again$/,{"es": "no se pudo descomprimir este zip ({1}). Puede estar dañado, descárgalo de nuevo", "pt": "não foi possível descompactar este zip ({1}). Pode estar danificado, baixe de novo", "fr": "impossible de décompresser ce zip ({1}). Il est peut-être endommagé, téléchargez-le à nouveau", "de": "dieses Zip konnte nicht entpackt werden ({1}). Es ist vielleicht beschädigt, lade es neu herunter", "it": "impossibile estrarre questo zip ({1}). Potrebbe essere danneggiato, scaricalo di nuovo"}],
[/^(\d+) files were unpacked, then: (.*)$/,{"es": "{1} archivos se descomprimieron, y luego: {t2}", "pt": "{1} arquivos foram descompactados, e depois: {t2}", "fr": "{1} fichiers ont été décompressés, puis : {t2}", "de": "{1} Dateien wurden entpackt, dann: {t2}", "it": "{1} file sono stati estratti, poi: {t2}"}],
[/^unpacked, but could not move the archive \((.*)\)\. Is it open in another program\?$/,{"es": "se descomprimió, pero no se pudo mover el comprimido ({1}). ¿Está abierto en otro programa?", "pt": "descompactado, mas não foi possível mover o arquivo compactado ({1}). Ele está aberto em outro programa?", "fr": "décompressé, mais impossible de déplacer l'archive ({1}). Est-elle ouverte dans un autre programme ?", "de": "entpackt, aber das Archiv konnte nicht verschoben werden ({1}). Ist es in einem anderen Programm geöffnet?", "it": "estratto, ma impossibile spostare l'archivio ({1}). È aperto in un altro programma?"}],
[/^to unpack (\S+) files I need 7-Zip \(free at 7-zip\.org\) or WinRAR\. Zip files always work$/,{"es": "para descomprimir archivos {1} necesito 7-Zip (gratis en 7-zip.org) o WinRAR. Los zip siempre funcionan", "pt": "para descompactar arquivos {1} eu preciso do 7-Zip (grátis em 7-zip.org) ou do WinRAR. Arquivos zip sempre funcionam", "fr": "pour décompresser les fichiers {1}, il me faut 7-Zip (gratuit sur 7-zip.org) ou WinRAR. Les fichiers zip fonctionnent toujours", "de": "um {1}-Dateien zu entpacken, brauche ich 7-Zip (kostenlos auf 7-zip.org) oder WinRAR. Zip-Dateien gehen immer", "it": "per estrarre i file {1} mi serve 7-Zip (gratis su 7-zip.org) o WinRAR. I file zip funzionano sempre"}],
[/^could not unpack it \((.*)\)\. The file may be damaged or need a password$/,{"es": "no se pudo descomprimir ({1}). El archivo puede estar dañado o necesitar contraseña", "pt": "não foi possível descompactar ({1}). O arquivo pode estar danificado ou precisar de senha", "fr": "impossible de décompresser ({1}). Le fichier est peut-être endommagé ou protégé par un mot de passe", "de": "konnte nicht entpackt werden ({1}). Die Datei ist vielleicht beschädigt oder braucht ein Passwort", "it": "impossibile estrarre ({1}). Il file potrebbe essere danneggiato o richiedere una password"}],
[/^could not place (.*) \((.*)\)$/,{"es": "no se pudo colocar {1} ({2})", "pt": "não foi possível colocar {1} ({2})", "fr": "impossible de placer {1} ({2})", "de": "{1} konnte nicht abgelegt werden ({2})", "it": "impossibile posizionare {1} ({2})"}],
[/^I could not find the Clean Installer program inside (.*)$/,{"es": "No pude encontrar el programa Clean Installer dentro de {1}", "pt": "Não encontrei o programa Clean Installer dentro de {1}", "fr": "Je n'ai pas trouvé le programme Clean Installer dans {1}", "de": "Ich habe das Programm Clean Installer in {1} nicht gefunden", "it": "Non ho trovato il programma Clean Installer dentro {1}"}],
[/^the Clean Installer folder no longer exists: (.*)$/,{"es": "la carpeta del Clean Installer ya no existe: {1}", "pt": "a pasta do Clean Installer não existe mais: {1}", "fr": "le dossier du Clean Installer n'existe plus : {1}", "de": "der Clean-Installer-Ordner existiert nicht mehr: {1}", "it": "la cartella del Clean Installer non esiste più: {1}"}],
[/^could not start the Clean Installer \((.*)\)$/,{"es": "no se pudo abrir el Clean Installer ({1})", "pt": "não foi possível abrir o Clean Installer ({1})", "fr": "impossible de lancer le Clean Installer ({1})", "de": "der Clean Installer konnte nicht gestartet werden ({1})", "it": "impossibile avviare il Clean Installer ({1})"}],
[/^could not move the pack \((.*)\)\. Is it still open in the Clean Installer\?$/,{"es": "no se pudo mover el pack ({1}). ¿Sigue abierto en el Clean Installer?", "pt": "não foi possível mover o pack ({1}). Ele ainda está aberto no Clean Installer?", "fr": "impossible de déplacer le pack ({1}). Est-il encore ouvert dans le Clean Installer ?", "de": "das Pack konnte nicht verschoben werden ({1}). Ist es noch im Clean Installer geöffnet?", "it": "impossibile spostare il pack ({1}). È ancora aperto nel Clean Installer?"}],
["NUMBERED"]],R=[];
RAW.forEach(function(r){
if(r[0]==='FILELINE')R.push([/^- (.+) \(([^()]*)\)$/,function(m){var t=each(m[2]);return t===m[2]?null:'- '+m[1]+'  ('+t+')'}]);
else if(r[0]==='NUMBERED')R.push([/^(\d+)\. (.+)$/,function(m){var t=tr(m[2]);return t===m[2]?null:m[1]+'. '+t}]);
else{var tpl=r[1][lang];if(tpl!=null)R.push([r[0],function(m){return render(tpl,m)}])}});
function adj(core,out){if(out==null)return out;
var i=out.search(/[A-Za-zÀ-ÿ]/);
if(/^[A-Z]/.test(core)&&i>=0)out=out.slice(0,i)+out.charAt(i).toUpperCase()+out.slice(i+1);
var cEnd=/\.$/.test(core),oEnd=/[.!?]$/.test(out);
if(cEnd&&!oEnd)out+='.';
if(!cEnd&&/[^.]\.$/.test(out))out=out.slice(0,-1);
return out}
function rules(c){for(var i=0;i<R.length;i++){var m=c.match(R[i][0]);if(m){var o=R[i][1](m);if(o!=null)return o}}return null}
function look(core){if(D[core]!=null)return D[core];
var n=nk(core);if(D2[n]!=null)return adj(core,D2[n]);
var o=rules(core);if(o!=null)return o;
var c2=lf(core.replace(/\.$/,''));
if(c2!==core){o=rules(c2);if(o==null)o=rules(c2+'.');if(o!=null)return adj(core,o)}
return null}
function tr(s){if(!s)return s;var lead=s.match(/^\s*/)[0],trail=s.match(/\s*$/)[0];
var core=s.trim().replace(/\s+/g,' ');if(!core||!/[A-Za-z]/.test(core))return s;
var r=look(core);
if(r==null){var parts=core.split(/(?<=[.!?])\s+(?=["(A-Z])/);
if(parts.length>1){var outp=[],i=0;while(i<parts.length){var got=null,j;for(j=parts.length;j>i;j--){got=look(parts.slice(i,j).join(' '));if(got!=null)break}if(got==null){outp=null;break}outp.push(got);i=j}if(outp)r=outp.join(' ')}}
return r==null?s:lead+r+trail}
function skip(el){return !el||el.closest('script,style,textarea,td.id,#troot,.gskeep,#gslang')||el.classList.contains('f')}
function doAttrs(x){['placeholder','title'].forEach(function(a){var v=x.getAttribute(a);if(v&&x.__gsa!==v){var t=tr(v);x.__gsa=t;if(t!==v)x.setAttribute(a,t)}})}
function doNode(n){if(n.nodeType===3){if(n.__gs===n.nodeValue||skip(n.parentElement))return;var v=tr(n.nodeValue);n.__gs=v;if(v!==n.nodeValue)n.nodeValue=v;return}
if(n.nodeType!==1||n.closest('script,style'))return;doAttrs(n);
var w=document.createTreeWalker(n,NodeFilter.SHOW_TEXT|NodeFilter.SHOW_ELEMENT),x;
while((x=w.nextNode())){if(x.nodeType===3)doNode(x);else doAttrs(x)}}
doNode(document.body);
new MutationObserver(function(ms){ms.forEach(function(m){if(m.type==='characterData'||m.type==='attributes')doNode(m.target);else m.addedNodes.forEach(doNode)})}).observe(document.body,{subtree:true,childList:true,characterData:true,attributes:true,attributeFilter:['placeholder','title']});
var oc=window.confirm,oa=window.alert;
window.confirm=function(m){return oc.call(window,tr(String(m)))};
window.alert=function(m){return oa.call(window,tr(String(m)))};
window.GS_TR={tr:tr,lines:function(s){return s.split('\n').map(function(l){return tr(l)}).join('\n')}};
document.documentElement.classList.remove('gs-wait');
})();
</script>{{end}}`
~~~~

## lang.go

SHA-256: `e18c5cd1da84333d5eb0dba1b5a68b5454c651b1d362d13178344cb71b5d5cc4`

~~~~go
package main

// Messages in the console window, in the language picked on the welcome
// screen or in the report.

var uiLang = "" // "en", "es", "pt", "fr", "de", "it" or "" (not chosen yet, English)

func validLang(l string) bool {
	switch l {
	case "en", "es", "pt", "fr", "de", "it":
		return true
	}
	return false
}

// Each list follows consoleKeys, in the same order.
var consoleKeys = []string{
	"The scan only reads your files. Your files are never deleted.",
	"Files are moved or unzipped only when you click a button in the report.",
	"I could not find a Sims 2 Downloads folder in the usual places.",
	"Drag your Downloads folder onto this program, or paste its full path here and press Enter:",
	"I found more than one Downloads folder:",
	"Type the number of the one to check and press Enter: ",
	"This is not a folder I can open: %s\n",
	"Checking:",
	"Something went wrong:",
	"I could not save the report:",
	"\nDone in %s. %d packages checked.\n",
	"Report saved to:",
	"Move buttons are not available this time:",
	"The report is open at",
	"KEEP THIS WINDOW OPEN while you use the report. The buttons that move files need it.",
	"When you are done, press Enter here or close this window.",
	"\nPress Enter to close this window.",
	"Looking through folders...",
	"Reading %d package files...",
	"  ...%d of %d",
	"Checking for identical files...",
	"Comparing %d resources across files...",
	"Checking %d object IDs...",
	"Taken out for testing:",
	"Put back in Downloads:",
	"Scanning again...",
	"Empty package moved out:",
	"Empty package put back:",
	"Unzipped %s: %s added, %d already there. Archive moved to %s\n",
	"file",
	"Opening in the Clean Installer:",
	"Installed %s: %d new, pack moved to %s\n",
	"Pack put away:",
	"Test folder is now:",
	"Your browser is opening Grim Sweeper. Choose your language there and press the button to start reading your files.",
	"If it does not open, paste this address in your browser:",
	"Renamed your %q folder to %q.\n",
	"Choose your Sims 2 Downloads folder",
	"Grim Sweeper found more than one Downloads folder. Which one should it check?",
	"Grim Sweeper could not start:",
}

var consoleText = map[string][]string{
	"es": {
		"El escaneo solo lee tus archivos. Tus archivos nunca se borran.",
		"Los archivos solo se mueven o se descomprimen cuando haces clic en un botón del reporte.",
		"No encontré una carpeta Downloads de Los Sims 2 en los lugares de siempre.",
		"Arrastra tu carpeta Downloads sobre este programa, o pega aquí su ruta completa y presiona Enter:",
		"Encontré más de una carpeta Downloads:",
		"Escribe el número de la que quieres revisar y presiona Enter: ",
		"Esta no es una carpeta que pueda abrir: %s\n",
		"Revisando:",
		"Algo salió mal:",
		"No pude guardar el reporte:",
		"\nListo en %s. %d packages revisados.\n",
		"Reporte guardado en:",
		"Los botones para mover no están disponibles esta vez:",
		"El reporte está abierto en",
		"DEJA ESTA VENTANA ABIERTA mientras usas el reporte. Los botones que mueven archivos la necesitan.",
		"Cuando termines, presiona Enter aquí o cierra esta ventana.",
		"\nPresiona Enter para cerrar esta ventana.",
		"Revisando las carpetas...",
		"Leyendo %d archivos package...",
		"  ...%d de %d",
		"Buscando archivos idénticos...",
		"Comparando %d recursos entre archivos...",
		"Revisando %d IDs de objeto...",
		"Sacado para pruebas:",
		"Regresado a Downloads:",
		"Escaneando de nuevo...",
		"Package vacío sacado:",
		"Package vacío regresado:",
		"Descomprimido %s: %s agregados, %d ya estaban. Comprimido movido a %s\n",
		"archivo",
		"Abriendo en el Clean Installer:",
		"Instalado %s: %d nuevos, pack movido a %s\n",
		"Pack guardado:",
		"La carpeta de pruebas ahora es:",
		"Tu navegador está abriendo Grim Sweeper. Elige ahí tu idioma y presiona el botón para empezar a leer tus archivos.",
		"Si no se abre, pega esta dirección en tu navegador:",
		"Cambié el nombre de tu carpeta %q a %q.\n",
		"Elige tu carpeta Downloads de Los Sims 2",
		"Grim Sweeper encontró más de una carpeta Downloads. ¿Cuál reviso?",
		"Grim Sweeper no pudo iniciar:",
	},
	"pt": {
		"A verificação só lê seus arquivos. Seus arquivos nunca são apagados.",
		"Os arquivos só são movidos ou descompactados quando você clica num botão do relatório.",
		"Não encontrei uma pasta Downloads do The Sims 2 nos lugares de sempre.",
		"Arraste sua pasta Downloads para este programa, ou cole aqui o caminho completo e pressione Enter:",
		"Encontrei mais de uma pasta Downloads:",
		"Digite o número da que você quer verificar e pressione Enter: ",
		"Esta não é uma pasta que eu consiga abrir: %s\n",
		"Verificando:",
		"Algo deu errado:",
		"Não consegui salvar o relatório:",
		"\nPronto em %s. %d packages verificados.\n",
		"Relatório salvo em:",
		"Os botões de mover não estão disponíveis desta vez:",
		"O relatório está aberto em",
		"DEIXE ESTA JANELA ABERTA enquanto usa o relatório. Os botões que movem arquivos precisam dela.",
		"Quando terminar, pressione Enter aqui ou feche esta janela.",
		"\nPressione Enter para fechar esta janela.",
		"Olhando as pastas...",
		"Lendo %d arquivos package...",
		"  ...%d de %d",
		"Procurando arquivos idênticos...",
		"Comparando %d recursos entre arquivos...",
		"Verificando %d IDs de objeto...",
		"Retirado para teste:",
		"Devolvido ao Downloads:",
		"Verificando de novo...",
		"Package vazio retirado:",
		"Package vazio devolvido:",
		"Descompactado %s: %s adicionados, %d já estavam lá. Arquivo compactado movido para %s\n",
		"arquivo",
		"Abrindo no Clean Installer:",
		"Instalado %s: %d novos, pack movido para %s\n",
		"Pack guardado:",
		"A pasta de teste agora é:",
		"Seu navegador está abrindo o Grim Sweeper. Escolha seu idioma lá e clique no botão para começar a ler seus arquivos.",
		"Se não abrir, cole este endereço no navegador:",
		"Mudei o nome da sua pasta %q para %q.\n",
		"Escolha sua pasta Downloads do The Sims 2",
		"O Grim Sweeper encontrou mais de uma pasta Downloads. Qual devo verificar?",
		"O Grim Sweeper não conseguiu iniciar:",
	},
	"fr": {
		"L'analyse ne fait que lire vos fichiers. Vos fichiers ne sont jamais supprimés.",
		"Les fichiers ne sont déplacés ou décompressés que lorsque vous cliquez sur un bouton du rapport.",
		"Je n'ai pas trouvé de dossier Downloads des Sims 2 aux endroits habituels.",
		"Glissez votre dossier Downloads sur ce programme, ou collez ici son chemin complet et appuyez sur Entrée :",
		"J'ai trouvé plusieurs dossiers Downloads :",
		"Tapez le numéro de celui à analyser et appuyez sur Entrée : ",
		"Ce n'est pas un dossier que je peux ouvrir : %s\n",
		"Analyse de :",
		"Une erreur s'est produite :",
		"Je n'ai pas pu enregistrer le rapport :",
		"\nTerminé en %s. %d packages analysés.\n",
		"Rapport enregistré dans :",
		"Les boutons de déplacement ne sont pas disponibles cette fois :",
		"Le rapport est ouvert à l'adresse",
		"GARDEZ CETTE FENÊTRE OUVERTE pendant que vous utilisez le rapport. Les boutons qui déplacent des fichiers en ont besoin.",
		"Quand vous avez fini, appuyez sur Entrée ici ou fermez cette fenêtre.",
		"\nAppuyez sur Entrée pour fermer cette fenêtre.",
		"Parcours des dossiers...",
		"Lecture de %d fichiers package...",
		"  ...%d sur %d",
		"Recherche des fichiers identiques...",
		"Comparaison de %d ressources entre fichiers...",
		"Vérification de %d ID d'objet...",
		"Retiré pour test :",
		"Remis dans Downloads :",
		"Nouvelle analyse...",
		"Package vide retiré :",
		"Package vide remis :",
		"Décompressé %s : %s ajoutés, %d déjà présents. Archive déplacée vers %s\n",
		"fichier",
		"Ouverture dans le Clean Installer :",
		"Installé %s : %d nouveaux, pack déplacé vers %s\n",
		"Pack rangé :",
		"Le dossier de test est maintenant :",
		"Votre navigateur ouvre Grim Sweeper. Choisissez votre langue et appuyez sur le bouton pour commencer à lire vos fichiers.",
		"S'il ne s'ouvre pas, collez cette adresse dans votre navigateur :",
		"J'ai renommé votre dossier %q en %q.\n",
		"Choisissez votre dossier Downloads des Sims 2",
		"Grim Sweeper a trouvé plusieurs dossiers Downloads. Lequel analyser ?",
		"Grim Sweeper n'a pas pu démarrer :",
	},
	"de": {
		"Die Prüfung liest deine Dateien nur. Deine Dateien werden nie gelöscht.",
		"Dateien werden nur verschoben oder entpackt, wenn du im Bericht auf einen Knopf klickst.",
		"Ich habe an den üblichen Orten keinen Downloads-Ordner von Die Sims 2 gefunden.",
		"Zieh deinen Downloads-Ordner auf dieses Programm oder füge hier seinen vollständigen Pfad ein und drück Enter:",
		"Ich habe mehr als einen Downloads-Ordner gefunden:",
		"Gib die Nummer des zu prüfenden Ordners ein und drück Enter: ",
		"Diesen Ordner kann ich nicht öffnen: %s\n",
		"Prüfe:",
		"Etwas ist schiefgelaufen:",
		"Ich konnte den Bericht nicht speichern:",
		"\nFertig in %s. %d Packages geprüft.\n",
		"Bericht gespeichert unter:",
		"Die Verschieben-Knöpfe sind diesmal nicht verfügbar:",
		"Der Bericht ist geöffnet unter",
		"LASS DIESES FENSTER OFFEN, solange du den Bericht nutzt. Die Knöpfe, die Dateien verschieben, brauchen es.",
		"Wenn du fertig bist, drück hier Enter oder schließ dieses Fenster.",
		"\nDrück Enter, um dieses Fenster zu schließen.",
		"Durchsuche die Ordner...",
		"Lese %d Package-Dateien...",
		"  ...%d von %d",
		"Suche identische Dateien...",
		"Vergleiche %d Ressourcen zwischen Dateien...",
		"Prüfe %d Objekt-IDs...",
		"Zum Testen herausgenommen:",
		"Zurück in Downloads:",
		"Prüfe erneut...",
		"Leeres Package herausgenommen:",
		"Leeres Package zurückgelegt:",
		"Entpackt %s: %s hinzugefügt, %d waren schon da. Archiv verschoben nach %s\n",
		"Datei",
		"Öffne im Clean Installer:",
		"Installiert %s: %d neu, Pack verschoben nach %s\n",
		"Pack weggeräumt:",
		"Der Testordner ist jetzt:",
		"Dein Browser öffnet Grim Sweeper. Wähl dort deine Sprache und drück den Knopf, um mit dem Lesen deiner Dateien zu beginnen.",
		"Wenn er sich nicht öffnet, füge diese Adresse in deinen Browser ein:",
		"Ich habe deinen Ordner %q in %q umbenannt.\n",
		"Wähle deinen Downloads-Ordner von Die Sims 2",
		"Grim Sweeper hat mehrere Downloads-Ordner gefunden. Welcher soll geprüft werden?",
		"Grim Sweeper konnte nicht starten:",
	},
	"it": {
		"La scansione legge soltanto i tuoi file. I tuoi file non vengono mai cancellati.",
		"I file vengono spostati o estratti solo quando clicchi un pulsante nel rapporto.",
		"Non ho trovato una cartella Downloads di The Sims 2 nei posti soliti.",
		"Trascina la tua cartella Downloads su questo programma, o incolla qui il percorso completo e premi Invio:",
		"Ho trovato più di una cartella Downloads:",
		"Scrivi il numero di quella da controllare e premi Invio: ",
		"Questa non è una cartella che posso aprire: %s\n",
		"Controllo:",
		"Qualcosa è andato storto:",
		"Non sono riuscito a salvare il rapporto:",
		"\nFatto in %s. %d package controllati.\n",
		"Rapporto salvato in:",
		"I pulsanti per spostare non sono disponibili questa volta:",
		"Il rapporto è aperto su",
		"TIENI APERTA QUESTA FINESTRA mentre usi il rapporto. I pulsanti che spostano i file ne hanno bisogno.",
		"Quando hai finito, premi Invio qui o chiudi questa finestra.",
		"\nPremi Invio per chiudere questa finestra.",
		"Guardo le cartelle...",
		"Leggo %d file package...",
		"  ...%d di %d",
		"Cerco file identici...",
		"Confronto %d risorse tra i file...",
		"Controllo %d ID oggetto...",
		"Tolto per i test:",
		"Rimesso in Downloads:",
		"Nuova scansione...",
		"Package vuoto tolto:",
		"Package vuoto rimesso:",
		"Estratto %s: %s aggiunti, %d c'erano già. Archivio spostato in %s\n",
		"file",
		"Apro nel Clean Installer:",
		"Installato %s: %d nuovi, pack spostato in %s\n",
		"Pack messo via:",
		"La cartella di test ora è:",
		"Il tuo browser sta aprendo Grim Sweeper. Scegli lì la tua lingua e premi il pulsante per iniziare a leggere i tuoi file.",
		"Se non si apre, incolla questo indirizzo nel browser:",
		"Ho rinominato la tua cartella %q in %q.\n",
		"Scegli la tua cartella Downloads di The Sims 2",
		"Grim Sweeper ha trovato più di una cartella Downloads. Quale devo controllare?",
		"Grim Sweeper non è riuscito ad avviarsi:",
	},
}

var consoleMaps = func() map[string]map[string]string {
	out := map[string]map[string]string{}
	for l, list := range consoleText {
		if len(list) != len(consoleKeys) {
			panic("console messages for " + l + " do not match the English list")
		}
		m := map[string]string{}
		for i, k := range consoleKeys {
			m[k] = list[i]
		}
		out[l] = m
	}
	return out
}()

// T returns a console message in the picked language.
func T(s string) string {
	if m, ok := consoleMaps[uiLang]; ok {
		if v, ok := m[s]; ok {
			return v
		}
	}
	return s
}
~~~~

## macapp.go

SHA-256: `bc3b6b1267d64614e854c35491e66c68ca772d069fb5d1775922d7c02bc54540`

~~~~go
package main

// Running as "Grim Sweeper.app" on a Mac: there is no console window, so
// questions use the Mac's own dialogs and the program quits from the report.

import (
	"os"
	"os/exec"
	"runtime"
	"strings"
)

// inMacApp reports whether the program was started from inside a .app bundle.
func inMacApp() bool {
	if runtime.GOOS != "darwin" {
		return false
	}
	exe, err := os.Executable()
	return err == nil && strings.Contains(exe, ".app/Contents/MacOS/")
}

// systemLang guesses the language from the Mac's settings, "" when unknown.
func systemLang() string {
	if runtime.GOOS != "darwin" {
		return ""
	}
	out, err := exec.Command("defaults", "read", "-g", "AppleLocale").Output()
	if err != nil || len(out) < 2 {
		return ""
	}
	if l := strings.ToLower(string(out[:2])); validLang(l) {
		return l
	}
	return ""
}

// The texts travel in environment variables, never inside the script.
func osa(script string, env ...string) (string, error) {
	cmd := exec.Command("osascript", "-e", "activate\n"+script) // bring the dialog to the front
	cmd.Env = append(os.Environ(), env...)
	out, err := cmd.Output()
	return strings.TrimSpace(string(out)), err
}

func macPickFolder(prompt string) string {
	p, err := osa(`POSIX path of (choose folder with prompt (system attribute "GS_PROMPT"))`, "GS_PROMPT="+prompt)
	if err != nil {
		return ""
	}
	return strings.TrimSuffix(p, "/")
}

func macPickFromList(prompt string, items []string) string {
	p, err := osa(`set AppleScript's text item delimiters to linefeed
set L to text items of (system attribute "GS_ITEMS")
set r to choose from list L with prompt (system attribute "GS_PROMPT") default items {item 1 of L}
if r is false then return ""
return item 1 of r`, "GS_PROMPT="+prompt, "GS_ITEMS="+strings.Join(items, "\n"))
	if err != nil {
		return ""
	}
	return p
}

func macAlert(msg string) {
	osa(`display alert "Grim Sweeper" message (system attribute "GS_MSG")`, "GS_MSG="+msg)
}
~~~~

## build_mac.sh

SHA-256: `ea731708ec5e444233ec347888070c5d10571808fea6c6c13551d2f112471e46`

~~~~sh
#!/bin/sh
# Builds "Grim Sweeper.app" for Apple Silicon and Intel Macs.
# On a Mac it uses Apple's own tools (lipo, codesign). Elsewhere it uses
# rcodesign (cargo install apple-codesign). The signature is ad hoc: it names
# no developer, so macOS asks before opening the app the first time.
set -e
A="Grim Sweeper.app"
rm -rf "$A" && mkdir -p "$A/Contents/MacOS" "$A/Contents/Resources"
for arch in arm64 amd64; do
  CGO_ENABLED=0 GOOS=darwin GOARCH=$arch go build -trimpath -ldflags "-s -w" -o "gs_$arch" .
done
if command -v lipo >/dev/null; then lipo -create -output "$A/Contents/MacOS/GrimSweeper" gs_arm64 gs_amd64
else rcodesign macho-universal-create -o "$A/Contents/MacOS/GrimSweeper" gs_arm64 gs_amd64 >/dev/null; fi
rm gs_arm64 gs_amd64
chmod 755 "$A/Contents/MacOS/GrimSweeper"
cp app.icns "$A/Contents/Resources/"
cp Info.plist "$A/Contents/"
if command -v codesign >/dev/null; then codesign --force --sign - "$A"
else rcodesign sign "$A" >/dev/null 2>&1; fi
echo "Done: $A"
~~~~

## Info.plist

SHA-256: `f4d81a4a1328ac0a47e72f08a67e5fc89156ae28cd42e80a7c34d39307a5eb27`

~~~~xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0"><dict>
<key>CFBundleName</key><string>Grim Sweeper</string>
<key>CFBundleDisplayName</key><string>Grim Sweeper</string>
<key>CFBundleIdentifier</key><string>rrh.grimsweeper</string>
<key>CFBundleExecutable</key><string>GrimSweeper</string>
<key>CFBundleIconFile</key><string>app</string>
<key>CFBundlePackageType</key><string>APPL</string>
<key>CFBundleShortVersionString</key><string>0.35</string>
<key>CFBundleVersion</key><string>0.35</string>
<key>LSMinimumSystemVersion</key><string>13.0</string>
<key>LSUIElement</key><true/>
<key>NSHumanReadableCopyright</key><string>Grim Sweeper, made for Yavive</string>
</dict></plist>
~~~~

## tools/mkrsrc/main.go

SHA-256: `06d2c32e5b05bcf43129472340c985c0d8f6ae6ad4aeafc99f81a1b337eb6abb`

~~~~go
// mkrsrc writes a Windows .syso resource file holding an application icon.
package main

import (
	"bytes"
	"encoding/binary"
	"os"
)

func main() {
	out := os.Args[1]
	var imgs [][]byte
	var sizes []int
	for _, a := range os.Args[2:] {
		b, err := os.ReadFile(a)
		if err != nil {
			panic(err)
		}
		imgs = append(imgs, b)
		w := int(binary.BigEndian.Uint32(b[16:20]))
		sizes = append(sizes, w)
	}
	n := len(imgs)
	// group icon resource
	var grp bytes.Buffer
	le := binary.LittleEndian
	binary.Write(&grp, le, []uint16{0, 1, uint16(n)})
	for i, b := range imgs {
		w := byte(sizes[i])
		if sizes[i] >= 256 {
			w = 0
		}
		grp.Write([]byte{w, w, 0, 0})
		binary.Write(&grp, le, uint16(1))
		binary.Write(&grp, le, uint16(32))
		binary.Write(&grp, le, uint32(len(b)))
		binary.Write(&grp, le, uint16(i+1))
	}
	// layout: root dir, type dirs, name dirs, lang dirs, data entries, data
	type leaf struct{ data []byte }
	dir := func(entries int) int { return 16 + 8*entries }
	rootOff := 0
	iconTypeOff := rootOff + dir(2)
	grpTypeOff := iconTypeOff + dir(n)
	langOff := grpTypeOff + dir(1) // n+1 lang dirs, each dir(1)
	dataEntOff := langOff + (n+1)*dir(1)
	dataOff := dataEntOff + (n+1)*16
	all := append(append([][]byte{}, imgs...), grp.Bytes())
	offs := make([]int, len(all))
	p := dataOff
	for i, d := range all {
		p = (p + 7) &^ 7
		offs[i] = p
		p += len(d)
	}
	sec := make([]byte, (p+7)&^7)
	putDir := func(at, ids int) {
		le.PutUint16(sec[at+14:], uint16(ids))
	}
	putEnt := func(at, id, off int, sub bool) {
		le.PutUint32(sec[at:], uint32(id))
		v := uint32(off)
		if sub {
			v |= 0x80000000
		}
		le.PutUint32(sec[at+4:], v)
	}
	putDir(rootOff, 2)
	putEnt(rootOff+16, 3, iconTypeOff, true)
	putEnt(rootOff+24, 14, grpTypeOff, true)
	putDir(iconTypeOff, n)
	for i := 0; i < n; i++ {
		putEnt(iconTypeOff+16+8*i, i+1, langOff+i*dir(1), true)
	}
	putDir(grpTypeOff, 1)
	putEnt(grpTypeOff+16, 1, langOff+n*dir(1), true)
	var relocs []int
	for i := 0; i <= n; i++ {
		ld := langOff + i*dir(1)
		putDir(ld, 1)
		putEnt(ld+16, 0x0409, dataEntOff+16*i, false)
		de := dataEntOff + 16*i
		le.PutUint32(sec[de:], uint32(offs[i])) // RVA, fixed up by the linker
		le.PutUint32(sec[de+4:], uint32(len(all[i])))
		relocs = append(relocs, de)
		copy(sec[offs[i]:], all[i])
	}
	// COFF object
	var f bytes.Buffer
	rawPtr := 20 + 40
	relPtr := rawPtr + len(sec)
	symPtr := relPtr + 10*len(relocs)
	binary.Write(&f, le, uint16(0x8664))
	binary.Write(&f, le, uint16(1))
	binary.Write(&f, le, uint32(0))
	binary.Write(&f, le, uint32(symPtr))
	binary.Write(&f, le, uint32(1))
	binary.Write(&f, le, uint16(0))
	binary.Write(&f, le, uint16(0))
	f.Write([]byte(".rsrc\x00\x00\x00"))
	binary.Write(&f, le, []uint32{0, 0, uint32(len(sec)), uint32(rawPtr), uint32(relPtr), 0})
	binary.Write(&f, le, uint16(len(relocs)))
	binary.Write(&f, le, uint16(0))
	binary.Write(&f, le, uint32(0x40000040))
	f.Write(sec)
	for _, r := range relocs {
		binary.Write(&f, le, uint32(r))
		binary.Write(&f, le, uint32(0))
		binary.Write(&f, le, uint16(3)) // IMAGE_REL_AMD64_ADDR32NB
	}
	f.Write([]byte(".rsrc\x00\x00\x00"))
	binary.Write(&f, le, uint32(0))
	binary.Write(&f, le, int16(1))
	binary.Write(&f, le, uint16(0))
	f.Write([]byte{3, 0})
	binary.Write(&f, le, uint32(4)) // empty string table
	if err := os.WriteFile(out, f.Bytes(), 0o644); err != nil {
		panic(err)
	}
}
~~~~

## i18n/dict.py

SHA-256: `9d80fd3b507b01f8f775f7dfb89a16bbac4cee8b48100ea796a631fc80f9cb34`

~~~~python
# English text as shown in the report -> Mexican Spanish
D = {
# header and summary
"a Downloads checker for The Sims 2": "un revisor de la carpeta Downloads de Los Sims 2",
"Sul sul! Here is what I found in your Downloads.": "¡Sul sul! Esto es lo que encontré en tu carpeta Downloads.",
"package files": "archivos package",
"total size": "tamaño total",
"folders": "carpetas",
"resources inside them": "recursos dentro de ellos",
"things worth a look": "cosas que vale la pena revisar",
"Language": "Idioma",
"Choose where to start:": "Elige por dónde empezar:",
"Close Grim Sweeper": "Cerrar Grim Sweeper",
"Grim Sweeper is closed. You can close this tab now.": "Grim Sweeper está cerrado. Ya puedes cerrar esta pestaña.",
# nav and section titles
"Broken or unreadable files": "Archivos dañados o ilegibles",
"Files cut short": "Archivos incompletos",
"Empty packages": "Packages vacíos",
"Files made for another game": "Archivos hechos para otro juego",
"Not installed yet": "Aún sin instalar",
"Switched off or misnamed": "Desactivados o mal nombrados",
"Buried too deep or path too long": "Demasiado escondidos o con ruta muy larga",
"Tidy up": "Limpieza",
"Mod conflicts": "Conflictos entre mods",
"Same ID, same file name": "Mismo ID, mismo nombre de archivo",
"Same ID, similar file names": "Mismo ID, nombres de archivo parecidos",
"Same ID, different file names": "Mismo ID, nombres de archivo distintos",
"Content replaced by another file": "Contenido reemplazado por otro archivo",
"Identical files": "Archivos idénticos",
"Same file name, different content": "Mismo nombre, distinto contenido",
"Shared pieces that are identical": "Piezas compartidas idénticas",
# group subtitles
"Files nobody is looking after: broken, unread or left behind.": "Archivos que nadie está cuidando: dañados, sin leer o abandonados.",
"Mods and content that cannot behave together. She has noticed.": "Mods y contenido que no saben portarse bien juntos. Ella ya se dio cuenta.",
"Time to say goodbye to the extra copies.": "Hora de decirles adiós a las copias de más.",
"He takes a mod away for testing. Unlike the real one, he brings it back.": "Se lleva un mod para hacer pruebas. A diferencia del de verdad, sí lo devuelve.",
"Something is on fire in your game? Describe it and take the problem to an AI chat.": "¿Algo se está quemando en tu juego? Descríbelo y lleva el problema a un chat de IA.",
# bar
"Filter by file or folder name...": "Filtrar por nombre de archivo o carpeta...",
"Hide reviewed": "Ocultar revisados",
"Clear all checks": "Quitar todas las marcas",
"Collapse all": "Contraer todo",
"Expand all": "Expandir todo",
"Your browser is not saving checks for this file, they will reset when you close it.": "Tu navegador no está guardando las marcas de este archivo. Se borrarán cuando lo cierres.",
"Reviewed": "Revisado",
"all reviewed": "todo revisado",
"Clear every Reviewed check in this report?": "¿Quitar todas las marcas de Revisado de este reporte?",
"Click to collapse or expand": "Clic para contraer o expandir",
"What to do:": "Qué hacer:",
"Nothing found. All clear here.": "No se encontró nada. Todo en orden aquí.",
"loads last, likely wins": "carga al final, probablemente gana",
"identical": "idéntico",
"different": "distinto",
# Social Worker sections
"These are not valid package files. The game cannot use them, and a broken file can slow loading or cause crashes.": "Estos no son archivos package válidos. El juego no puede usarlos, y un archivo dañado puede hacer lenta la carga o causar cierres inesperados.",
"remove them and download a fresh copy.": "quítalos y descarga una copia nueva.",
"Part of the file is missing, usually from an interrupted download or a bad unzip.": "Le falta una parte al archivo, casi siempre por una descarga interrumpida o una descompresión mal hecha.",
"download these again.": "vuelve a descargarlos.",
"These look like normal package files, but there is nothing inside them. The game opens them, finds nothing to use, and carries on without a word, so whatever you installed them for (a default replacement, an object, a mod) never shows up. This usually means a download failed, an archive did not unzip properly, or the file was saved while empty.": "Parecen archivos package normales, pero no tienen nada adentro. El juego los abre, no encuentra nada que usar y sigue sin decir nada, así que lo que querías con ellos (un reemplazo default, un objeto, un mod) nunca aparece. Casi siempre significa que una descarga falló, que un archivo comprimido no se descomprimió bien o que el archivo se guardó vacío.",
"download these again from the creator's page. Objects and replacements are usually tens of KB or more, so a new copy of only a few hundred bytes is empty too. In that case unzip the download first or try another browser.": "vuelve a descargarlos desde la página del creador. Los objetos y reemplazos suelen pesar decenas de KB o más, así que una copia nueva de solo unos cientos de bytes también está vacía. En ese caso, descomprime primero la descarga o prueba con otro navegador.",
"download these again from the creator's page. Objects and replacements are usually tens of KB or more, so a new copy of only a few hundred bytes is empty too. In that case unzip the download first or try another browser. The Move buttons put the empty files in": "vuelve a descargarlos desde la página del creador. Los objetos y reemplazos suelen pesar decenas de KB o más, así que una copia nueva de solo unos cientos de bytes también está vacía. En ese caso, descomprime primero la descarga o prueba con otro navegador. Los botones para mover ponen los archivos vacíos en",
", in the same folders they had in Downloads, and you can put them back at any time.": ", en las mismas carpetas que tenían en Downloads, y puedes regresarlos cuando quieras.",
"Sims 3 and Sims 4 also use .package files, but The Sims 2 cannot read them.": "Los Sims 3 y Los Sims 4 también usan archivos .package, pero Los Sims 2 no pueden leerlos.",
"move these out of your Sims 2 Downloads folder.": "sácalos de tu carpeta Downloads de Los Sims 2.",
"Zip, rar, 7z and Sims2Pack files do nothing while they sit in Downloads.": "Los archivos zip, rar, 7z y Sims2Pack no hacen nada mientras estén en Downloads.",
"unzip them, or install Sims2Pack files with the Clean Installer, then remove the archive.": "descomprímelos, o instala los Sims2Pack con el Clean Installer, y luego quita el archivo comprimido.",
"unzip them, or install Sims2Pack files with the Clean Installer, then remove the archive. The Unzip buttons unpack an archive right where it is, never replace a file you already have, and then move the archive to": "descomprímelos, o instala los Sims2Pack con el Clean Installer, y luego quita el archivo comprimido. Los botones para descomprimir abren el archivo justo donde está, nunca reemplazan un archivo que ya tengas y luego mueven el comprimido a",
", in a folder named like the one it came from. For Sims2Pack files, \"Install with Clean Installer\" opens the pack in the Sims2Pack Clean Installer: click Install there once, then close its window. Grim Sweeper then moves the new package files next to where the pack was and puts the pack in": ", en una carpeta con el mismo nombre que la de origen. Para los Sims2Pack, \"Instalar con Clean Installer\" abre el pack en el Sims2Pack Clean Installer: dale clic a Install una sola vez y luego cierra su ventana. Después Grim Sweeper mueve los archivos package nuevos junto a donde estaba el pack y guarda el pack en",
"Files with a doubled or changed ending, such as .package.package or .package.off. Files that do not end in .package are not loaded.": "Archivos con la terminación repetida o cambiada, como .package.package o .package.off. Los archivos que no terminan en .package no se cargan.",
"Files five or more folders down may not be read by the game, and very long paths can fail on Windows.": "Puede que el juego no lea archivos que están cinco o más carpetas adentro, y las rutas muy largas pueden fallar en Windows.",
"move them closer to the top of Downloads.": "muévelos más arriba dentro de Downloads.",
"Harmless leftovers: system junk files and empty folders.": "Sobras inofensivas: archivos basura del sistema y carpetas vacías.",
# Crumplebottom
"Two or more files change the same piece of game behaviour, and their versions are different. Only one can be used, so part of the other mod will silently stop working.": "Dos o más archivos cambian la misma parte del comportamiento del juego, y sus versiones son distintas. Solo uno puede usarse, así que una parte del otro mod dejará de funcionar sin avisar.",
"check whether the files are two versions of the same mod (keep the newer one) or two different mods (check the creators' notes for compatibility). Some mods are designed to override another on purpose, so not every entry here is a problem.": "revisa si los archivos son dos versiones del mismo mod (quédate con la más nueva) o dos mods distintos (revisa las notas de los creadores sobre compatibilidad). Algunos mods están hechos para reemplazar a otro a propósito, así que no todo lo de aquí es un problema.",
"Packages with exactly the same file name, sitting in different folders, that carry the same object ID. Almost always one download installed twice, or an old and a new version of it. Only one can show up in the game.": "Packages con exactamente el mismo nombre, en carpetas distintas, que tienen el mismo ID de objeto. Casi siempre es una descarga instalada dos veces, o una versión vieja y una nueva. Solo uno puede aparecer en el juego.",
"keep one copy, the newest if they differ.": "quédate con una copia, la más nueva si son distintas.",
"Looking for a file you have twice under the same name? When the two copies are exactly alike they are listed in": "¿Buscas un archivo que tienes dos veces con el mismo nombre? Cuando las dos copias son exactamente iguales aparecen en",
"or in": "o en",
"Packages with related names that carry the same object ID, such as a mod and its v2, a fix, a copy or an alternate version. Only one can show up in the game.": "Packages con nombres relacionados que tienen el mismo ID de objeto, como un mod y su v2, un arreglo, una copia o una versión alternativa. Solo uno puede aparecer en el juego.",
"they are probably versions of one thing. Keep the one you want.": "probablemente son versiones de lo mismo. Quédate con la que quieras.",
"Packages whose names have nothing in common but carry the same object ID. These are most likely different objects fighting over one ID: only one shows up in the catalogue, or objects swap places in your lots.": "Packages cuyos nombres no tienen nada en común pero tienen el mismo ID de objeto. Lo más probable es que sean objetos distintos peleándose por un ID: solo uno aparece en el catálogo, o los objetos se cambian de lugar en tus solares.",
"decide which object you want and take the other out.": "decide qué objeto quieres y saca el otro.",
"Two or more files carry the same mesh, texture or other content piece with different contents. The game uses only one of them. This is normal for a fix or an edited version, and a problem when it is an accident.": "Dos o más archivos traen la misma malla, textura u otra pieza de contenido, pero distinta por dentro. El juego usa solo uno. Es normal en un arreglo o una versión editada, y es un problema cuando pasa por accidente.",
"if one file is a fixed or newer version of the other, you can usually remove the older one.": "si un archivo es la versión arreglada o más nueva del otro, normalmente puedes quitar el más viejo.",
# Dag Dag
"keep one copy from each group.": "quédate con una copia de cada grupo.",
"keep one copy from each group. \"Keep one of each\" leaves the copy in the last folder and takes the others out for testing.": "quédate con una copia de cada grupo. \"Quedarme con uno de cada uno\" deja la copia de la última carpeta y saca las demás para pruebas.",
"Files with the same name in different folders that are not the same inside. Often an old and a new version of one download.": "Archivos con el mismo nombre en carpetas distintas que no son iguales por dentro. Muchas veces es una versión vieja y una nueva de la misma descarga.",
"compare dates and sizes, and keep the version you want.": "compara fechas y tamaños, y quédate con la versión que quieras.",
"Different files that include the very same piece, for example a mesh bundled into more than one download. This is harmless. It is listed so you know the files overlap.": "Archivos distintos que incluyen exactamente la misma pieza, por ejemplo una malla incluida en más de una descarga. Es inofensivo. Aparece aquí para que sepas que esos archivos se enciman.",
# Boobasnot
"Does this conflict with... Paste the name of a mod to see if another file edits the same thing.": "¿Esto choca con...? Pega el nombre de un mod para ver si otro archivo cambia lo mismo.",
"Paste a file name, for example: Sim Blender.package": "Pega un nombre de archivo, por ejemplo: Sim Blender.package",
"Check for conflicts": "Buscar conflictos",
"How it works": "Cómo funciona",
"Paste or type the name of a file from your Downloads. The whole name or just a part of it works, with or without \".package\" at the end. If several files match, pick the one you mean from the list.": "Pega o escribe el nombre de un archivo de tu carpeta Downloads. Sirve el nombre completo o solo una parte, con o sin \".package\" al final. Si coinciden varios archivos, elige el que buscas en la lista.",
"I then show every other file in your Downloads that carries the same piece of the game: the same behaviour, object ID, mesh or texture. For each one you see whether the two versions are different (a real conflict) or identical (harmless), which file loads last and probably wins, and the names of the shared pieces when they have one.": "Luego te muestro todos los demás archivos de tu Downloads que traen la misma pieza del juego: el mismo comportamiento, ID de objeto, malla o textura. En cada uno ves si las dos versiones son distintas (un conflicto real) o idénticas (inofensivo), qué archivo carga al final y probablemente gana, y los nombres de las piezas compartidas cuando tienen nombre.",
"I only compare files that were inside Downloads during this scan. Mods you took out for testing and the game's own files are not included, so use \"Scan again\" after moving things.": "Solo comparo archivos que estaban en Downloads durante este escaneo. Los mods que sacaste para pruebas y los archivos propios del juego no se incluyen, así que usa \"Escanear de nuevo\" después de mover cosas.",
"Mod conflict": "Conflicto entre mods",
"Another file changes the same game behaviour and the versions are different. Only one can work.": "Otro archivo cambia el mismo comportamiento del juego y las versiones son distintas. Solo uno puede funcionar.",
"Same object ID": "Mismo ID de objeto",
"These files use the same object ID. Only one of them can show up in the game.": "Estos archivos usan el mismo ID de objeto. Solo uno de ellos puede aparecer en el juego.",
"Content replaced": "Contenido reemplazado",
"Another file carries the same mesh or texture with different contents. Only one is used.": "Otro archivo trae la misma malla o textura, pero distinta por dentro. Solo se usa una.",
"Same name, different content": "Mismo nombre, distinto contenido",
"Another file has this name with different content. One may be an old version.": "Otro archivo tiene este nombre con distinto contenido. Uno puede ser una versión vieja.",
"Exact copy": "Copia exacta",
"An exact copy of this file. Harmless, but one can go.": "Una copia exacta de este archivo. Inofensiva, pero una puede irse.",
"Identical shared pieces": "Piezas compartidas idénticas",
"These files include the very same pieces. Harmless.": "Estos archivos incluyen exactamente las mismas piezas. Inofensivo.",
"The files have exactly the same name.": "Los archivos tienen exactamente el mismo nombre.",
"The files have similar names, so they are probably versions of one download.": "Los archivos tienen nombres parecidos, así que probablemente son versiones de la misma descarga.",
"The files have different names, so they are probably different objects.": "Los archivos tienen nombres distintos, así que probablemente son objetos distintos.",
"No conflict found.": "No se encontró ningún conflicto.",
"No other file in your Downloads edits the same thing as this one.": "Ningún otro archivo de tu Downloads cambia lo mismo que este.",
"Yes.": "Sí.",
"No real conflict.": "Ningún conflicto real.",
"Only harmless overlaps found.": "Solo se encontraron coincidencias inofensivas.",
"Shared with:": "Compartido con:",
"Loads last and probably wins:": "Carga al final y probablemente gana:",
"This file loads last, so it probably wins.": "Este archivo carga al final, así que probablemente gana.",
"Show in the report": "Ver en el reporte",
"No package file in your Downloads has": "Ningún archivo package de tu Downloads tiene",
"in its name. Try a shorter part of the name.": "en su nombre. Prueba con una parte más corta del nombre.",
"Paste or type a file name first.": "Primero pega o escribe un nombre de archivo.",
# Wabadebadoo
"Describe the problem and I will write a ready message for an AI chat, with what this scan found about it.": "Describe el problema y te escribo un mensaje listo para un chat de IA, con lo que este escaneo encontró al respecto.",
"Example: I installed a replacement for the police car but it does not change": "Ejemplo: instalé un reemplazo para la patrulla de policía pero no cambia",
"Make a prompt for an AI chat": "Hacer un prompt para un chat de IA",
"Your prompt is ready": "Tu prompt está listo",
"Fill in the blanks under \"Details only I know\" (you can type right in the box), then copy it and paste it into an AI chat. A screenshot of the problem helps a lot too. It shows file and folder names from inside Downloads only, never your user name or full paths.": "Llena los espacios en blanco de \"Detalles que solo yo sé\" (puedes escribir directo en el cuadro), luego cópialo y pégalo en un chat de IA. Una captura de pantalla del problema también ayuda mucho. Solo muestra nombres de archivos y carpetas de dentro de Downloads, nunca tu nombre de usuario ni rutas completas.",
"Copy prompt": "Copiar prompt",
"Our suggestion:": "Nuestra sugerencia:",
"paste the prompt into Claude and pick the Fable model. Any AI chat can work, and none of them is always right, so treat the answer as advice: test a change by moving a file out of Downloads, never by deleting it.": "pega el prompt en Claude y elige el modelo Fable. Cualquier chat de IA puede servir, y ninguno tiene siempre la razón, así que toma la respuesta como un consejo: prueba un cambio sacando un archivo de Downloads, nunca borrándolo.",
"Write what is going wrong in your own words and mention the item or the creator. I pick out the important words and look for files, folders and objects in your Downloads with those names.": "Escribe con tus palabras qué está fallando y menciona el objeto o el creador. Yo tomo las palabras importantes y busco archivos, carpetas y objetos en tu Downloads con esos nombres.",
"Then I write a message you can paste into an AI chat. It holds your problem, what this scan found for the matching files, and the facts about each one: size, which game it is for, the objects inside with their IDs, and the model they use. It also has a few blanks for things only you know, like when the problem happens and what you installed.": "Luego escribo un mensaje que puedes pegar en un chat de IA. Incluye tu problema, lo que este escaneo encontró en los archivos que coinciden y los datos de cada uno: tamaño, para qué juego es, los objetos que tiene con sus IDs y el modelo que usan. También trae unos espacios en blanco para cosas que solo tú sabes, como cuándo pasa el problema y qué instalaste.",
"I work offline by matching words, so if the prompt lists no matching files, try the creator's name or part of the real file name and press the button again.": "Trabajo sin internet comparando palabras, así que si el prompt no muestra archivos que coincidan, prueba con el nombre del creador o con parte del nombre real del archivo y vuelve a presionar el botón.",
"Describe the problem first.": "Primero describe el problema.",
"I could not pick out the name of an item or creator. Add a word or two that would be in the file name.": "No pude identificar el nombre de un objeto o creador. Agrega una o dos palabras que estarían en el nombre del archivo.",
"No matching file found": "No se encontró ningún archivo que coincida",
"Nothing in your Downloads folder has these words in a file, folder or object name:": "Nada en tu carpeta Downloads tiene estas palabras en el nombre de un archivo, carpeta u objeto:",
"The download may not be in this Downloads folder at all, or may be named very differently. Try the creator's name or part of the real file name.": "Puede que la descarga ni siquiera esté en esta carpeta Downloads, o que tenga un nombre muy distinto. Prueba con el nombre del creador o con parte del nombre real del archivo.",
"If you installed it as a zip or Sims2Pack, check the section \"Not installed yet\".": "Si lo instalaste como zip o Sims2Pack, revisa la sección \"Aún sin instalar\".",
"Probable causes": "Causas probables",
"The scan found": "El escaneo",
"nothing wrong": "no encontró nada mal",
"Loads over it:": "Carga encima de este:",
"Other file:": "Otro archivo:",
"Other files:": "Otros archivos:",
"no findings": "sin hallazgos",
"Also worth checking": "También vale la pena revisar",
"Copied. Paste it into your AI chat. We suggest Claude with the Fable model.": "Copiado. Pégalo en tu chat de IA. Te sugerimos Claude con el modelo Fable.",
"Copied. Paste it into your AI chat.": "Copiado. Pégalo en tu chat de IA.",
"Press Ctrl+C to copy the selected text.": "Presiona Ctrl+C para copiar el texto seleccionado.",
# causes (describe)
"This file is cut short, so the game may load only part of it.": "Este archivo está incompleto, así que puede que el juego solo cargue una parte.",
"This file is empty inside, so the game loads nothing from it. Download it again.": "Este archivo está vacío por dentro, así que el juego no carga nada de él. Descárgalo de nuevo.",
"This file was made for another Sims game. The Sims 2 ignores it.": "Este archivo se hizo para otro juego de Los Sims. Los Sims 2 lo ignoran.",
"This is still an archive. The game never loaded what is inside it.": "Esto sigue siendo un archivo comprimido. El juego nunca cargó lo que tiene adentro.",
"The name does not end in .package, so the game skips this file.": "El nombre no termina en .package, así que el juego se salta este archivo.",
"The path to this file is very long and may fail to load.": "La ruta de este archivo es muy larga y podría no cargar.",
"This file sits five or more folders deep and may not be read.": "Este archivo está cinco o más carpetas adentro y puede que no se lea.",
"It shares an object ID with another file. Only one of them can show up in the game.": "Comparte un ID de objeto con otro archivo. Solo uno de ellos puede aparecer en el juego.",
"Another file has the same name with different content. You may be running an old version.": "Otro archivo tiene el mismo nombre con distinto contenido. Puede que estés usando una versión vieja.",
"There is an exact copy of this file. Harmless, but one can go.": "Hay una copia exacta de este archivo. Inofensiva, pero una puede irse.",
"It shares identical pieces with another file. Harmless.": "Comparte piezas idénticas con otro archivo. Inofensivo.",
"Another file changes the same game behaviour and loads later, so it probably wins. This file may be doing nothing.": "Otro archivo cambia el mismo comportamiento del juego y carga después, así que probablemente gana. Puede que este archivo no esté haciendo nada.",
"Another file carries the same mesh or texture and loads later, so it probably wins. This file may be doing nothing.": "Otro archivo trae la misma malla o textura y carga después, así que probablemente gana. Puede que este archivo no esté haciendo nada.",
"This file loads last and overrides part of another file. If what you expected comes from the other file, this one is blocking it.": "Este archivo carga al final y reemplaza parte de otro archivo. Si lo que esperabas viene del otro archivo, este lo está bloqueando.",
# tips
"A replacement only works when nothing else replaces the same thing. Look for a second replacement under a different name or from another creator.": "Un reemplazo solo funciona cuando nada más reemplaza lo mismo. Busca un segundo reemplazo con otro nombre o de otro creador.",
"Delete the game cache files (Groups.cache and Accessory.cache in your Sims 2 documents folder), then restart the game.": "Borra los archivos de caché del juego (Groups.cache y Accessory.cache en tu carpeta de documentos de Los Sims 2) y luego reinicia el juego.",
"Check the download page: it may need an expansion pack, or it may replace only one version of the item.": "Revisa la página de descarga: puede que necesite una expansión, o que solo reemplace una versión del objeto.",
"Make sure custom content is turned on in the game options.": "Asegúrate de que el contenido personalizado esté activado en las opciones del juego.",
"Blue flashing or invisible items usually mean a missing mesh or texture. Download the mesh again from the creator's page. A missing piece check is planned for a later version of Grim Sweeper.": "Los objetos que parpadean en azul o son invisibles casi siempre significan que falta una malla o textura. Vuelve a descargar la malla desde la página del creador. Una revisión de piezas faltantes está planeada para una versión futura de Grim Sweeper.",
"Take out your newest downloads first. If the crash stops, add them back half at a time until it returns.": "Primero saca tus descargas más nuevas. Si el juego deja de cerrarse, regrésalas de mitad en mitad hasta que vuelva a pasar.",
"Delete the game cache files (Groups.cache and Accessory.cache), then restart.": "Borra los archivos de caché del juego (Groups.cache y Accessory.cache) y luego reinicia.",
"Items that vanish or swap places usually share an object ID with another download. See the \"Same ID\" sections.": "Los objetos que desaparecen o se cambian de lugar casi siempre comparten un ID de objeto con otra descarga. Revisa las secciones \"Mismo ID\".",
"A recolour only shows up when its mesh is also installed.": "Un recolor solo aparece cuando su malla también está instalada.",
"Two mods that change the same behaviour cannot both work. See the section \"Mod conflicts\".": "Dos mods que cambian el mismo comportamiento no pueden funcionar los dos. Revisa la sección \"Conflictos entre mods\".",
"Check that the mod matches your game version and expansion packs.": "Revisa que el mod sea para tu versión del juego y tus expansiones.",
"Broken files and exact copies make loading slower. Clear the red and amber sections first.": "Los archivos dañados y las copias exactas hacen más lenta la carga. Primero limpia las secciones rojas y rosas.",
"Take out half of your downloads and test. Repeat with the half that still has the problem until you find the file.": "Saca la mitad de tus descargas y prueba. Repite con la mitad que sigue teniendo el problema hasta encontrar el archivo.",
# prompt lines
"I play The Sims 2 on PC with custom content and mods. I scanned my Downloads folder with a tool called Grim Sweeper, and I need help finding the cause of a problem.": "Juego Los Sims 2 en PC con contenido personalizado y mods. Escaneé mi carpeta Downloads con una herramienta llamada Grim Sweeper y necesito ayuda para encontrar la causa de un problema.",
"MY PROBLEM": "MI PROBLEMA",
"DETAILS ONLY I KNOW (I filled these in before sending)": "DETALLES QUE SOLO YO SÉ (los llené antes de enviar)",
"- Game edition (Ultimate Collection, Legacy Collection, discs, or Mac Super Collection):": "- Edición del juego (Ultimate Collection, Legacy Collection, discos o Mac Super Collection):",
"- When it happens (what my Sim is doing, which NPC, vehicle or event shows up):": "- Cuándo pasa (qué está haciendo mi Sim, qué NPC, vehículo o evento aparece):",
"- What I installed for this (file name, creator, and download link if I have it):": "- Qué instalé para esto (nombre del archivo, creador y enlace de descarga si lo tengo):",
"- What I already tried:": "- Qué ya intenté:",
"- Did I fully close and restart the game after installing (yes / no):": "- ¿Cerré por completo y reinicié el juego después de instalar? (sí / no):",
"- Was the problem already happening when I last saved (for example a car or NPC already on its way or parked):": "- ¿El problema ya estaba pasando cuando guardé la última vez? (por ejemplo, un coche o NPC que ya venía en camino o estaba estacionado):",
"- I can send a screenshot of the problem: yes / no": "- Puedo mandar una captura de pantalla del problema: sí / no",
"WHAT THE SCAN FOUND FOR THE FILES THAT MATCH MY DESCRIPTION": "LO QUE EL ESCANEO ENCONTRÓ EN LOS ARCHIVOS QUE COINCIDEN CON MI DESCRIPCIÓN",
"Scan found no problems with the matching files.": "El escaneo no encontró problemas en los archivos que coinciden.",
"The tool could not pick out an item or creator name from my description, so it matched no files.": "La herramienta no pudo identificar el nombre de un objeto o creador en mi descripción, así que no encontró archivos.",
"FILES THAT MATCH MY DESCRIPTION (paths are inside my Downloads folder, with file size, number of items inside, which game the file is for, the objects inside with their IDs, and the model each object uses)": "ARCHIVOS QUE COINCIDEN CON MI DESCRIPCIÓN (las rutas son dentro de mi carpeta Downloads, con el tamaño del archivo, cuántos elementos tiene, para qué juego es, los objetos que tiene con sus IDs y el modelo que usa cada objeto)",
"made for another game, not The Sims 2": "hecho para otro juego, no para Los Sims 2",
"not a readable package file": "no es un archivo package legible",
"not a .package file, the game skips it": "no es un archivo .package, el juego se lo salta",
"Sims 2 package, but empty": "package de Los Sims 2, pero vacío",
"Sims 2 package": "package de Los Sims 2",
"MY DOWNLOADS FOLDER AT A GLANCE": "MI CARPETA DOWNLOADS DE UN VISTAZO",
"WHAT THE SCAN CANNOT SEE": "LO QUE EL ESCANEO NO PUEDE VER",
"Missing meshes or textures, which expansion packs I have, my game version, the game's own files, and anything outside the Downloads folder. It also cannot tell which object in the game I am looking at. \"Loads last\" in the findings is the tool's best guess from alphabetical order.": "Mallas o texturas faltantes, qué expansiones tengo, mi versión del juego, los archivos propios del juego y cualquier cosa fuera de la carpeta Downloads. Tampoco puede saber qué objeto del juego estoy viendo. \"Carga al final\" en los hallazgos es la mejor suposición de la herramienta según el orden alfabético.",
"COMMON CAUSES WORTH CHECKING": "CAUSAS COMUNES QUE VALE LA PENA REVISAR",
"- A download made for another game. The Sims 3 and The Sims 4 also use .package files, and some creators make the same item for several games.": "- Una descarga hecha para otro juego. Los Sims 3 y Los Sims 4 también usan archivos .package, y algunos creadores hacen el mismo objeto para varios juegos.",
"- A file far too small for what it should hold. Objects and replacements are usually tens of KB or more, so a file of a few hundred bytes is probably empty or a failed download.": "- Un archivo demasiado pequeño para lo que debería tener. Los objetos y reemplazos suelen pesar decenas de KB o más, así que un archivo de unos cientos de bytes probablemente está vacío o es una descarga fallida.",
"- A replacement made for a different object than the one I see. The game often has several objects that share one look. For example, the Law Enforcement carpool, the police who answer calls, and the Pets animal control officer all drive the same police car, and a default replacement only changes the one it was made for.": "- Un reemplazo hecho para un objeto distinto al que veo. El juego muchas veces tiene varios objetos que comparten la misma apariencia. Por ejemplo, el coche de la carrera de Policía, la policía que atiende llamadas y el oficial de control de animales de Mascotas manejan la misma patrulla, y un reemplazo default solo cambia aquel para el que se hizo.",
"- Another file that replaces the same thing and loads later. Files that share an object ID replace each other.": "- Otro archivo que reemplaza lo mismo y carga después. Los archivos que comparten un ID de objeto se reemplazan entre sí.",
"- A change made while the game was running, or an NPC or car that was already on its way when the game was saved. The game needs a full restart to pick up new downloads.": "- Un cambio hecho mientras el juego estaba abierto, o un NPC o coche que ya venía en camino cuando se guardó el juego. El juego necesita reiniciarse por completo para tomar las descargas nuevas.",
"HOW I WOULD LIKE YOU TO HELP": "CÓMO ME GUSTARÍA QUE ME AYUDES",
"1. List the most probable causes, most likely first, and say why.": "1. Haz una lista de las causas más probables, la más probable primero, y explica por qué.",
"2. Give me step by step checks I can do, in plain language.": "2. Dame revisiones paso a paso que yo pueda hacer, en lenguaje sencillo.",
"3. If any details above are missing or you need more information, ask me up to three short questions first.": "3. Si falta algún detalle de arriba o necesitas más información, primero hazme hasta tres preguntas cortas.",
"4. If a screenshot would help, ask me for one.": "4. Si una captura de pantalla ayudaría, pídemela.",
"5. Do not tell me to delete files. Suggest moving a file out of Downloads to test, so I can put it back.": "5. No me digas que borre archivos. Sugiere sacar un archivo de Downloads para probar, así puedo regresarlo.",
# Repo Man and live buttons
"Mods you take out for testing go to:": "Los mods que sacas para pruebas se van a:",
"Browse...": "Buscar...",
"Use the default folder": "Usar la carpeta predeterminada",
"Paste a path": "Pegar una ruta",
"Scan again": "Escanear de nuevo",
"Scanning...": "Escaneando...",
"Paste a folder path, for example D:\\Sims Stuff": "Pega la ruta de una carpeta, por ejemplo D:\\Cosas Sims",
"Use this folder": "Usar esta carpeta",
"Waiting in your test folder:": "Esperando en tu carpeta de pruebas:",
"These files are out of the game for now. Put one back to return it to its original folder in Downloads.": "Estos archivos están fuera del juego por ahora. Regresa uno para devolverlo a su carpeta original en Downloads.",
"The \"Take out for testing\" buttons appear when you open the report by running Grim Sweeper, and work while its window stays open.": "Los botones \"Sacar para pruebas\" aparecen cuando abres el reporte ejecutando Grim Sweeper, y funcionan mientras su ventana siga abierta.",
"Grim Sweeper is closed. Run it again to move files.": "Grim Sweeper está cerrado. Vuelve a abrirlo para mover archivos.",
"Take out for testing": "Sacar para pruebas",
"Put back in Downloads": "Regresar a Downloads",
"Out for testing": "Fuera para pruebas",
"Something went wrong.": "Algo salió mal.",
"Back to the default folder.": "De vuelta a la carpeta predeterminada.",
"A folder window is opening. It may appear behind this browser window.": "Se está abriendo una ventana para elegir carpeta. Puede aparecer detrás de esta ventana del navegador.",
"No folder picked, nothing changed.": "No elegiste ninguna carpeta, no cambió nada.",
"Paste a folder path first.": "Primero pega la ruta de una carpeta.",
"Nothing left to take out here.": "Ya no queda nada que sacar aquí.",
"Nothing here is out for testing.": "Nada de aquí está fuera para pruebas.",
"Take out all in this section": "Sacar todo lo de esta sección",
"Take out all in this group": "Sacar todo lo de este grupo",
"Put all back": "Regresar todo",
"Keep one of each, take out the rest": "Quedarme con uno de cada uno, sacar el resto",
"Keep the last one, take out the rest": "Quedarme con el último, sacar el resto",
"Nothing to do: every group here already has just one copy in Downloads.": "Nada que hacer: cada grupo de aquí ya tiene una sola copia en Downloads.",
"Nothing to do: every ID here already has just one file in Downloads.": "Nada que hacer: cada ID de aquí ya tiene un solo archivo en Downloads.",
"last folder": "última carpeta",
"Move out": "Sacar",
"Put back": "Regresar",
"Moved out": "Sacado",
"All moved out": "Todo sacado",
"Unzipped": "Descomprimido",
"Unzipping...": "Descomprimiendo...",
"Unzip here": "Descomprimir aquí",
"All unzipped": "Todo descomprimido",
"Done. Press \"Scan again\" to check the new files.": "Listo. Presiona \"Escanear de nuevo\" para revisar los archivos nuevos.",
"Install with Clean Installer": "Instalar con Clean Installer",
"Put away": "Guardado",
"Installed": "Instalado",
"Waiting for the Clean Installer window...": "Esperando la ventana del Clean Installer...",
"If Windows asks for permission to open the Clean Installer, choose Yes.": "Si Windows pide permiso para abrir el Clean Installer, elige Sí.",
"The Clean Installer closed right away and nothing new appeared.": "El Clean Installer se cerró de inmediato y no apareció nada nuevo.",
"Nothing new appeared in Downloads, Teleport, LotCatalog or SavedSims, so the pack stays here.": "No apareció nada nuevo en Downloads, Teleport, LotCatalog ni SavedSims, así que el pack se queda aquí.",
"If you did install it, use \"Put the pack away\".": "Si sí lo instalaste, usa \"Guardar el pack\".",
"Put the pack away": "Guardar el pack",
"Sims2Pack Clean Installer:": "Sims2Pack Clean Installer:",
"Not found": "No encontrado",
"Change folder": "Cambiar carpeta",
"Paste the Clean Installer folder, for example D:\\Sims 2 Clean Installer": "Pega la carpeta del Clean Installer, por ejemplo D:\\Sims 2 Clean Installer",
# server and Go messages
"wrong host": "servidor equivocado",
"this report is out of date, close it and run Grim Sweeper again": "este reporte ya es viejo, ciérralo y vuelve a abrir Grim Sweeper",
"wrong method": "método equivocado",
"bad request": "solicitud inválida",
"empty path": "ruta vacía",
"not a relative path": "no es una ruta relativa",
"not a path inside the folder": "no es una ruta dentro de la carpeta",
"only .package files can be moved": "solo se pueden mover archivos .package",
"the file is no longer there": "el archivo ya no está ahí",
"that is not a normal file": "ese no es un archivo normal",
"a file with this name is already in the other folder, nothing was moved": "ya hay un archivo con este nombre en la otra carpeta, no se movió nada",
"a file with this name is already in Grimsweeper_empty, nothing was moved": "ya hay un archivo con este nombre en Grimsweeper_empty, no se movió nada",
"a file with this name is already in Downloads, nothing was moved": "ya hay un archivo con este nombre en Downloads, no se movió nada",
"the copy did not match the original": "la copia no coincidió con el original",
"no folder chosen": "no elegiste ninguna carpeta",
"that is not a full folder path": "esa no es la ruta completa de una carpeta",
"that folder does not exist": "esa carpeta no existe",
"that folder is inside Downloads, so the game would still load the mods. Pick a folder outside Downloads": "esa carpeta está dentro de Downloads, así que el juego seguiría cargando los mods. Elige una carpeta fuera de Downloads",
"that folder contains your Downloads folder. Pick a different one": "esa carpeta contiene tu carpeta Downloads. Elige otra",
"I could not open the folder window here. Paste the folder path below.": "No pude abrir la ventana para elegir carpeta aquí. Pega la ruta de la carpeta abajo.",
"the archive is no longer there": "el archivo comprimido ya no está ahí",
"only .zip, .rar and .7z files can be unpacked here": "aquí solo se pueden descomprimir archivos .zip, .rar y .7z",
"the archive is empty, so nothing was unpacked and it stays where it is": "el archivo comprimido está vacío, así que no se descomprimió nada y se queda donde está",
"the archive is too large": "el archivo comprimido es demasiado grande",
"only .Sims2Pack files can be installed here": "aquí solo se pueden instalar archivos .Sims2Pack",
"the Sims2Pack Clean Installer only runs on Windows": "el Sims2Pack Clean Installer solo funciona en Windows",
"I could not find the Sims2Pack Clean Installer. Set its folder under \"Not installed yet\"": "No pude encontrar el Sims2Pack Clean Installer. Indica su carpeta en \"Aún sin instalar\"",
"Windows asked for permission to open the Clean Installer and the answer was No, so nothing was installed": "Windows pidió permiso para abrir el Clean Installer y la respuesta fue No, así que no se instaló nada",
"the Clean Installer needs administrator permission and I could not open it that way. Try running Grim Sweeper itself as administrator (right click, Run as administrator)": "el Clean Installer necesita permiso de administrador y no pude abrirlo así. Prueba ejecutar Grim Sweeper como administrador (clic derecho, Ejecutar como administrador)",
"the pack is no longer there": "el pack ya no está ahí",
"the Clean Installer stayed open for more than 30 minutes, so I stopped waiting. Nothing was moved": "el Clean Installer estuvo abierto más de 30 minutos, así que dejé de esperar. No se movió nada",
"a Clean Installer window is already open. Finish with that one first": "ya hay una ventana del Clean Installer abierta. Termina con esa primero",
# problem reasons from the scan
"not a package file (missing DBPF signature)": "no es un archivo package (le falta la firma DBPF)",
"file is cut short (index points past the end of the file)": "el archivo está incompleto (el índice apunta más allá del final del archivo)",
"file is empty (0 bytes)": "el archivo está vacío (0 bytes)",
}
~~~~

## i18n/rules.py

SHA-256: `f12ce6ee009fd6e012d92ae83e3fa8304389ed55fd32ad84d0282d0626223073`

~~~~python
# (JS regex, {lang: template}). Template: {1} group, {t1} translated group, {e1} each part translated,
# {M2} month, {1:one|many} plural by group 1, {?2:...} if group 2 present, {!2:...} if absent.
R=[
(r"^Checked on (\d+) (\w+) (\d+), (\S+) in (.+?)\. The scan itself changes nothing\.$",{
 'es':"Revisado el {1} {M2} {3}, {4} en {5}. El escaneo por sí solo no cambia nada.",
 'pt':"Verificado em {1} {M2} {3}, {4}, em {5}. A verificação em si não muda nada.",
 'fr':"Vérifié le {1} {M2} {3}, {4}, en {5}. L'analyse elle-même ne modifie rien.",
 'de':"Geprüft am {1}. {M2} {3}, {4}, in {5}. Die Prüfung selbst ändert nichts.",
 'it':"Controllato il {1} {M2} {3}, {4}, in {5}. La scansione di per sé non cambia nulla."}),
(r"^(\d+) of (\d+) reviewed$",{'es':"{1} de {2} revisados",'pt':"{1} de {2} revisados",'fr':"{1} sur {2} vérifiés",'de':"{1} von {2} geprüft",'it':"{1} su {2} controllati"}),
(r"^(\d+) reviewed, (\d+) to go$",{'es':"{1} {1:revisado|revisados}, {2:falta|faltan} {2}",'pt':"{1} {1:revisado|revisados}, {2:falta|faltam} {2}",'fr':"{1} {1:vérifié|vérifiés}, {2:reste|restent} {2}",'de':"{1} geprüft, {2} offen",'it':"{1} {1:controllato|controllati}, {2:manca|mancano} {2}"}),
(r"^And (\d+) more not shown\.$",{'es':"Y {1} más que no se muestran.",'pt':"E mais {1} que não são mostrados.",'fr':"Et {1} de plus, non affichés.",'de':"Und {1} weitere, nicht angezeigt.",'it':"E altri {1} non mostrati."}),
(r"^And (\d+) more groups not shown\.$",{'es':"Y {1} grupos más que no se muestran.",'pt':"E mais {1} grupos que não são mostrados.",'fr':"Et {1} groupes de plus, non affichés.",'de':"Und {1} weitere Gruppen, nicht angezeigt.",'it':"E altri {1} gruppi non mostrati."}),
(r"^And (\d+) more shared pieces\.$",{'es':"Y {1} piezas compartidas más.",'pt':"E mais {1} peças compartilhadas.",'fr':"Et {1} éléments partagés de plus.",'de':"Und {1} weitere gemeinsame Teile.",'it':"E altri {1} pezzi condivisi."}),
(r"^(\d+) files share (\d+) pieces?$",{'es':"{1} archivos comparten {2} {2:pieza|piezas}",'pt':"{1} arquivos compartilham {2} {2:peça|peças}",'fr':"{1} fichiers partagent {2} {2:élément|éléments}",'de':"{1} Dateien teilen {2} {2:Teil|Teile}",'it':"{1} file condividono {2} {2:pezzo|pezzi}"}),
(r"^(\d+) different$",{'es':"{1} {1:distinta|distintas}",'pt':"{1} {1:diferente|diferentes}",'fr':"{1} {1:différent|différents}",'de':"{1} unterschiedlich",'it':"{1} {1:diverso|diversi}"}),
(r"^These files are exact copies of each other under different names or in different folders\.( Removing the extras would free about (.+)\.)?$",{
 'es':"Estos archivos son copias exactas entre sí, con nombres distintos o en carpetas distintas.{?1: Quitar las de más liberaría unos {2}.}",
 'pt':"Estes arquivos são cópias exatas uns dos outros, com nomes diferentes ou em pastas diferentes.{?1: Remover as extras liberaria cerca de {2}.}",
 'fr':"Ces fichiers sont des copies exactes les uns des autres, sous des noms différents ou dans des dossiers différents.{?1: Supprimer les copies en trop libérerait environ {2}.}",
 'de':"Diese Dateien sind exakte Kopien voneinander, unter anderen Namen oder in anderen Ordnern.{?1: Die überzähligen zu entfernen würde etwa {2} freigeben.}",
 'it':"Questi file sono copie esatte l'uno dell'altro, con nomi diversi o in cartelle diverse.{?1: Rimuovere quelle in più libererebbe circa {2}.}"}),
(r"^(\d+) copies, (.+) each$",{'es':"{1} copias, {2} cada una",'pt':"{1} cópias, {2} cada",'fr':"{1} copies, {2} chacune",'de':"{1} Kopien, je {2}",'it':"{1} copie, {2} ciascuna"}),
(r"^Only the package header, with 0 items inside \((.+)\)\. The game loads nothing from it\.$",{
 'es':"Solo tiene el encabezado del package, con 0 elementos adentro ({1}). El juego no carga nada de él.",
 'pt':"Só tem o cabeçalho do package, com 0 itens dentro ({1}). O jogo não carrega nada dele.",
 'fr':"Seulement l'en-tête du package, avec 0 élément à l'intérieur ({1}). Le jeu n'en charge rien.",
 'de':"Nur der Package-Header, mit 0 Einträgen darin ({1}). Das Spiel lädt nichts daraus.",
 'it':"Solo l'intestazione del package, con 0 elementi dentro ({1}). Il gioco non ne carica nulla."}),
(r"^Holds only a compression list and no real content \((.+)\)\. The game loads nothing from it\.$",{
 'es':"Solo tiene una lista de compresión y nada de contenido real ({1}). El juego no carga nada de él.",
 'pt':"Só tem uma lista de compressão e nenhum conteúdo real ({1}). O jogo não carrega nada dele.",
 'fr':"Contient seulement une liste de compression et aucun vrai contenu ({1}). Le jeu n'en charge rien.",
 'de':"Enthält nur eine Komprimierungsliste und keinen echten Inhalt ({1}). Das Spiel lädt nichts daraus.",
 'it':"Contiene solo un elenco di compressione e nessun contenuto reale ({1}). Il gioco non ne carica nulla."}),
(r"^package is for a different game \(DBPF version (\S+), The Sims 2 uses 1\.x\)$",{
 'es':"el package es para otro juego (versión DBPF {1}, Los Sims 2 usan 1.x)",'pt':"o package é de outro jogo (versão DBPF {1}, o The Sims 2 usa 1.x)",'fr':"le package est pour un autre jeu (version DBPF {1}, Les Sims 2 utilisent 1.x)",'de':"das Package ist für ein anderes Spiel (DBPF-Version {1}, Die Sims 2 nutzt 1.x)",'it':"il package è per un altro gioco (versione DBPF {1}, The Sims 2 usa la 1.x)"}),
(r"^(\d+) of (\d+) resources point past the end of the file, the download was probably cut short$",{
 'es':"{1} de {2} recursos apuntan más allá del final del archivo, probablemente la descarga quedó incompleta",
 'pt':"{1} de {2} recursos apontam para além do fim do arquivo, o download provavelmente foi interrompido",
 'fr':"{1} ressources sur {2} pointent au-delà de la fin du fichier, le téléchargement a probablement été interrompu",
 'de':"{1} von {2} Ressourcen zeigen über das Dateiende hinaus, der Download wurde wohl abgebrochen",
 'it':"{1} risorse su {2} puntano oltre la fine del file, probabilmente il download si è interrotto"}),
(r"^Other files the game ignores: (.*)\. Read me files and pictures are fine to keep\.$",{
 'es':"Otros archivos que el juego ignora: {1}. Los archivos léeme y las imágenes se pueden quedar sin problema.",
 'pt':"Outros arquivos que o jogo ignora: {1}. Arquivos leia-me e imagens podem ficar sem problema.",
 'fr':"Autres fichiers ignorés par le jeu : {1}. Les fichiers lisez-moi et les images peuvent rester.",
 'de':"Andere Dateien, die das Spiel ignoriert: {1}. Liesmich-Dateien und Bilder können bleiben.",
 'it':"Altri file che il gioco ignora: {1}. I file leggimi e le immagini possono restare."}),
(r"^(\((\d+) groups?\))?\. Clothes, hair, skins and make up have no object ID, so they never appear here: their same named copies are in$",{
 'es':"{?1:({2} {2:grupo|grupos})}. La ropa, el pelo, las pieles y el maquillaje no tienen ID de objeto, así que nunca aparecen aquí: sus copias con el mismo nombre están en",
 'pt':"{?1:({2} {2:grupo|grupos})}. Roupas, cabelos, peles e maquiagem não têm ID de objeto, então nunca aparecem aqui: as cópias com o mesmo nome estão em",
 'fr':"{?1:({2} {2:groupe|groupes})}. Les vêtements, cheveux, peaux et maquillages n'ont pas d'ID d'objet, ils n'apparaissent donc jamais ici : leurs copies du même nom sont dans",
 'de':"{?1:({2} {2:Gruppe|Gruppen})}. Kleidung, Haare, Hauttöne und Make-up haben keine Objekt-ID und erscheinen daher nie hier: ihre gleichnamigen Kopien stehen unter",
 'it':"{?1:({2} {2:gruppo|gruppi})}. Vestiti, capelli, carnagioni e trucco non hanno un ID oggetto, quindi non compaiono mai qui: le loro copie con lo stesso nome sono in"}),
(r"^Made with Grim Sweeper (\S+)\. \"Loads last\" follows the usual rule that the game reads Downloads in alphabetical order, with loose files in a folder read after its subfolders\. Treat it as a strong hint\.$",{
 'es':"Hecho con Grim Sweeper {1}. \"Carga al final\" sigue la regla habitual de que el juego lee Downloads en orden alfabético, y los archivos sueltos de una carpeta se leen después de sus subcarpetas. Tómalo como una pista fuerte.",
 'pt':"Feito com Grim Sweeper {1}. \"Carrega por último\" segue a regra comum de que o jogo lê o Downloads em ordem alfabética, com os arquivos soltos de uma pasta lidos depois das subpastas. Considere uma pista forte.",
 'fr':"Fait avec Grim Sweeper {1}. « Chargé en dernier » suit la règle habituelle : le jeu lit Downloads par ordre alphabétique, et les fichiers isolés d'un dossier sont lus après ses sous-dossiers. Prenez-le comme un indice fort.",
 'de':"Erstellt mit Grim Sweeper {1}. „Lädt zuletzt“ folgt der üblichen Regel, dass das Spiel Downloads alphabetisch liest und lose Dateien eines Ordners nach seinen Unterordnern. Sieh es als starken Hinweis.",
 'it':"Creato con Grim Sweeper {1}. \"Carica per ultimo\" segue la regola comune per cui il gioco legge Downloads in ordine alfabetico, con i file sciolti di una cartella letti dopo le sue sottocartelle. Consideralo un indizio forte."}),
(r"^The game cannot read this file \((.+)\)\.$",{'es':"El juego no puede leer este archivo ({t1}).",'pt':"O jogo não consegue ler este arquivo ({t1}).",'fr':"Le jeu ne peut pas lire ce fichier ({t1}).",'de':"Das Spiel kann diese Datei nicht lesen ({t1}).",'it':"Il gioco non riesce a leggere questo file ({t1})."}),
(r"^with the (\d+) matching files?\. The cause is probably something the scan cannot see\. Check the list further down\.$",{
 'es':"en {1:el archivo que coincide|los {1} archivos que coinciden}. La causa probablemente es algo que el escaneo no puede ver. Revisa la lista de abajo.",
 'pt':"{1:no arquivo correspondente|nos {1} arquivos correspondentes}. A causa provavelmente é algo que a verificação não consegue ver. Veja a lista mais abaixo.",
 'fr':"{1:dans le fichier correspondant|dans les {1} fichiers correspondants}. La cause est probablement quelque chose que l'analyse ne peut pas voir. Voir la liste plus bas.",
 'de':"{1:in der passenden Datei|in den {1} passenden Dateien}. Die Ursache ist wohl etwas, das die Prüfung nicht sehen kann. Sieh dir die Liste weiter unten an.",
 'it':"{1:nel file corrispondente|nei {1} file corrispondenti}. La causa è probabilmente qualcosa che la scansione non può vedere. Controlla l'elenco più sotto."}),
(r"^Show in \"(.+)\"$",{'es':"Ver en \"{t1}\"",'pt':"Ver em \"{t1}\"",'fr':"Voir dans « {t1} »",'de':"In „{t1}“ anzeigen",'it':"Mostra in \"{t1}\""}),
(r"^And (\d+) more findings on matching files\.$",{'es':"Y {1} hallazgos más en archivos que coinciden.",'pt':"E mais {1} resultados em arquivos correspondentes.",'fr':"Et {1} constats de plus sur les fichiers correspondants.",'de':"Und {1} weitere Befunde bei passenden Dateien.",'it':"E altri {1} risultati sui file corrispondenti."}),
(r"^Files that match your description \((\d+)\)$",{'es':"Archivos que coinciden con tu descripción ({1})",'pt':"Arquivos que correspondem à sua descrição ({1})",'fr':"Fichiers correspondant à votre description ({1})",'de':"Dateien, die zu deiner Beschreibung passen ({1})",'it':"File che corrispondono alla tua descrizione ({1})"}),
(r"^(\d+) findings?$",{'es':"{1} {1:hallazgo|hallazgos}",'pt':"{1} {1:resultado|resultados}",'fr':"{1} {1:constat|constats}",'de':"{1} {1:Befund|Befunde}",'it':"{1} {1:risultato|risultati}"}),
(r"^And (\d+) more\. Add another word to narrow it down\.$",{'es':"Y {1} más. Agrega otra palabra para acotar la búsqueda.",'pt':"E mais {1}. Adicione outra palavra para restringir.",'fr':"Et {1} de plus. Ajoutez un autre mot pour affiner.",'de':"Und {1} weitere. Füge ein weiteres Wort hinzu, um einzugrenzen.",'it':"E altri {1}. Aggiungi un'altra parola per restringere."}),
(r"^No file matched all of your words, so these match (\d+) of (\d+)\.$",{'es':"Ningún archivo coincidió con todas tus palabras, así que estos coinciden con {1} de {2}.",'pt':"Nenhum arquivo correspondeu a todas as suas palavras, então estes correspondem a {1} de {2}.",'fr':"Aucun fichier ne correspond à tous vos mots, ceux-ci en ont donc {1} sur {2}.",'de':"Keine Datei passte zu allen deinen Wörtern, diese passen zu {1} von {2}.",'it':"Nessun file corrisponde a tutte le tue parole, quindi questi ne corrispondono {1} su {2}."}),
(r"^File: (.*)$",{'es':"Archivo: {1}",'pt':"Arquivo: {1}",'fr':"Fichier : {1}",'de':"Datei: {1}",'it':"File: {1}"}),
(r"^Other: (.*)$",{'es':"Otros: {1}",'pt':"Outros: {1}",'fr':"Autres : {1}",'de':"Andere: {1}",'it':"Altri: {1}"}),
(r"^No file matched the words: (.*)$",{'es':"Ningún archivo coincidió con las palabras: {1}",'pt':"Nenhum arquivo correspondeu às palavras: {1}",'fr':"Aucun fichier ne correspond aux mots : {1}",'de':"Keine Datei passte zu den Wörtern: {1}",'it':"Nessun file corrisponde alle parole: {1}"}),
("FILELINE",None),
(r"^(\d+) items? inside$",{'es':"{1} {1:elemento adentro|elementos adentro}",'pt':"{1} {1:item dentro|itens dentro}",'fr':"{1} {1:élément à l'intérieur|éléments à l'intérieur}",'de':"{1} {1:Eintrag|Einträge} darin",'it':"{1} {1:elemento|elementi} dentro"}),
(r"^objects inside \(with their IDs\): (.*)$",{'es':"objetos adentro (con sus IDs): {1}",'pt':"objetos dentro (com seus IDs): {1}",'fr':"objets à l'intérieur (avec leurs ID) : {1}",'de':"Objekte darin (mit ihren IDs): {1}",'it':"oggetti dentro (con i loro ID): {1}"}),
(r"^model it uses: (.*)$",{'es':"modelo que usa: {1}",'pt':"modelo que usa: {1}",'fr':"modèle utilisé : {1}",'de':"verwendetes Modell: {1}",'it':"modello usato: {1}"}),
(r"^- and (\d+) more$",{'es':"- y {1} más",'pt':"- e mais {1}",'fr':"- et {1} de plus",'de':"- und {1} weitere",'it':"- e altri {1}"}),
(r"^- Package files: (.*)$",{'es':"- Archivos package: {1}",'pt':"- Arquivos package: {1}",'fr':"- Fichiers package : {1}",'de':"- Package-Dateien: {1}",'it':"- File package: {1}"}),
(r"^(\d+) conflicts? with other files found\.$",{'es':"{1} {1:conflicto|conflictos} con otros archivos.",'pt':"{1} {1:conflito|conflitos} com outros arquivos.",'fr':"{1} {1:conflit|conflits} avec d'autres fichiers.",'de':"{1} {1:Konflikt|Konflikte} mit anderen Dateien.",'it':"{1} {1:conflitto|conflitti} con altri file."}),
(r"^(\d+) shared pieces? \((.*)\)(, (\d+) different|, all identical)$",{
 'es':"{1} {1:pieza compartida|piezas compartidas} ({2}){?4:, {4} {4:distinta|distintas}}{!4:, todas idénticas}",
 'pt':"{1} {1:peça compartilhada|peças compartilhadas} ({2}){?4:, {4} {4:diferente|diferentes}}{!4:, todas idênticas}",
 'fr':"{1} {1:élément partagé|éléments partagés} ({2}){?4:, {4} {4:différent|différents}}{!4:, tous identiques}",
 'de':"{1} gemeinsame{1:s Teil| Teile} ({2}){?4:, {4} unterschiedlich}{!4:, alle identisch}",
 'it':"{1} {1:pezzo condiviso|pezzi condivisi} ({2}){?4:, {4} {4:diverso|diversi}}{!4:, tutti identici}"}),
(r"^Such as: (.*)$",{'es':"Por ejemplo: {1}",'pt':"Por exemplo: {1}",'fr':"Par exemple : {1}",'de':"Zum Beispiel: {1}",'it':"Per esempio: {1}"}),
(r"^(\d+) files match\. Pick one, or type more of the name:$",{'es':"Coinciden {1} archivos. Elige uno o escribe más del nombre:",'pt':"{1} arquivos correspondem. Escolha um ou digite mais do nome:",'fr':"{1} fichiers correspondent. Choisissez-en un ou tapez davantage du nom :",'de':"{1} Dateien passen. Wähle eine aus oder tippe mehr vom Namen:",'it':"{1} file corrispondono. Scegline uno o scrivi più del nome:"}),
(r"^And (\d+) more\.$",{'es':"Y {1} más.",'pt':"E mais {1}.",'fr':"Et {1} de plus.",'de':"Und {1} weitere.",'it':"E altri {1}."}),
(r"^Done\. I keep the mods in a folder named \"(.+)\" inside the one you picked\.$",{'es':"Listo. Guardo los mods en una carpeta llamada \"{1}\" dentro de la que elegiste.",'pt':"Pronto. Guardo os mods numa pasta chamada \"{1}\" dentro da que você escolheu.",'fr':"C'est fait. Je range les mods dans un dossier nommé « {1} » à l'intérieur de celui que vous avez choisi.",'de':"Fertig. Ich lege die Mods in einen Ordner namens „{1}“ in dem von dir gewählten.",'it':"Fatto. Tengo le mod in una cartella chiamata \"{1}\" dentro quella che hai scelto."}),
(r"^(\d+) taken out for testing\.( (\d+) could not be moved: (.*))?$",{
 'es':"{1} {1:sacado|sacados} para pruebas.{?2: {3} no se {3:pudo|pudieron} mover: {t4}}",
 'pt':"{1} {1:retirado|retirados} para teste.{?2: {3} não {3:pôde|puderam} ser {3:movido|movidos}: {t4}}",
 'fr':"{1} {1:retiré|retirés} pour test.{?2: {3} n'{3:a|ont} pas pu être {3:déplacé|déplacés} : {t4}}",
 'de':"{1} zum Testen herausgenommen.{?2: {3} {3:konnte|konnten} nicht verschoben werden: {t4}}",
 'it':"{1} {1:tolto|tolti} per i test.{?2: {3} non {3:è stato spostato|sono stati spostati}: {t4}}"}),
(r"^(\d+) put back in Downloads\.( (\d+) could not be moved: (.*))?$",{
 'es':"{1} {1:regresado|regresados} a Downloads.{?2: {3} no se {3:pudo|pudieron} mover: {t4}}",
 'pt':"{1} {1:devolvido|devolvidos} ao Downloads.{?2: {3} não {3:pôde|puderam} ser {3:movido|movidos}: {t4}}",
 'fr':"{1} {1:remis|remis} dans Downloads.{?2: {3} n'{3:a|ont} pas pu être {3:déplacé|déplacés} : {t4}}",
 'de':"{1} zurück in Downloads.{?2: {3} {3:konnte|konnten} nicht verschoben werden: {t4}}",
 'it':"{1} {1:rimesso|rimessi} in Downloads.{?2: {3} non {3:è stato spostato|sono stati spostati}: {t4}}"}),
(r"^Taking out (\d+) of (\d+)\.\.\.$",{'es':"Sacando {1} de {2}...",'pt':"Retirando {1} de {2}...",'fr':"Retrait {1} sur {2}...",'de':"Nehme {1} von {2} heraus...",'it':"Tolgo {1} di {2}..."}),
(r"^Putting back (\d+) of (\d+)\.\.\.$",{'es':"Regresando {1} de {2}...",'pt':"Devolvendo {1} de {2}...",'fr':"Remise {1} sur {2}...",'de':"Lege {1} von {2} zurück...",'it':"Rimetto {1} di {2}..."}),
(r"^Take (\d+) files? out of Downloads for testing\? You can put them back at any time\.$",{
 'es':"¿Sacar {1} {1:archivo|archivos} de Downloads para pruebas? Puedes regresarlos cuando quieras.",
 'pt':"Retirar {1} {1:arquivo|arquivos} do Downloads para teste? Você pode devolvê-los quando quiser.",
 'fr':"Retirer {1} {1:fichier|fichiers} de Downloads pour test ? Vous pourrez les remettre à tout moment.",
 'de':"{1} {1:Datei|Dateien} zum Testen aus Downloads herausnehmen? Du kannst sie jederzeit zurücklegen.",
 'it':"Togliere {1} file da Downloads per i test? Puoi rimetterli quando vuoi."}),
(r"^Take (\d+) files? out for testing and leave one copy of each file in Downloads \(the one in the last folder\)\? You can put them back at any time\.$",{
 'es':"¿Sacar {1} {1:archivo|archivos} para pruebas y dejar una copia de cada archivo en Downloads (el de la última carpeta)? Puedes regresarlos cuando quieras.",
 'pt':"Retirar {1} {1:arquivo|arquivos} para teste e deixar uma cópia de cada arquivo no Downloads (a da última pasta)? Você pode devolvê-los quando quiser.",
 'fr':"Retirer {1} {1:fichier|fichiers} pour test et garder une copie de chaque fichier dans Downloads (celle du dernier dossier) ? Vous pourrez les remettre à tout moment.",
 'de':"{1} {1:Datei|Dateien} zum Testen herausnehmen und eine Kopie jeder Datei in Downloads lassen (die im letzten Ordner)? Du kannst sie jederzeit zurücklegen.",
 'it':"Togliere {1} file per i test e lasciare una copia di ogni file in Downloads (quella nell'ultima cartella)? Puoi rimetterli quando vuoi."}),
(r"^Take (\d+) files? out for testing and leave one file per ID in Downloads \(the one in the last folder\)\? You can put them back at any time\.$",{
 'es':"¿Sacar {1} {1:archivo|archivos} para pruebas y dejar un archivo por ID en Downloads (el de la última carpeta)? Puedes regresarlos cuando quieras.",
 'pt':"Retirar {1} {1:arquivo|arquivos} para teste e deixar um arquivo por ID no Downloads (o da última pasta)? Você pode devolvê-los quando quiser.",
 'fr':"Retirer {1} {1:fichier|fichiers} pour test et garder un fichier par ID dans Downloads (celui du dernier dossier) ? Vous pourrez les remettre à tout moment.",
 'de':"{1} {1:Datei|Dateien} zum Testen herausnehmen und eine Datei pro ID in Downloads lassen (die im letzten Ordner)? Du kannst sie jederzeit zurücklegen.",
 'it':"Togliere {1} file per i test e lasciare un file per ID in Downloads (quello nell'ultima cartella)? Puoi rimetterli quando vuoi."}),
(r"^Now in (.+)\.$",{'es':"Ahora en {1}.",'pt':"Agora em {1}.",'fr':"Maintenant dans {1}.",'de':"Jetzt in {1}.",'it':"Ora in {1}."}),
(r"^Move all out \((\d+)\)$",{'es':"Sacar todo ({1})",'pt':"Retirar tudo ({1})",'fr':"Tout retirer ({1})",'de':"Alle herausnehmen ({1})",'it':"Togli tutto ({1})"}),
(r"^Move (\d+) empty packages? out of Downloads into the Grimsweeper_empty folder\? They keep their folders, and you can put them back at any time\.$",{
 'es':"¿Sacar {1} {1:package vacío|packages vacíos} de Downloads a la carpeta Grimsweeper_empty? Conservan sus carpetas y puedes regresarlos cuando quieras.",
 'pt':"Retirar {1} {1:package vazio|packages vazios} do Downloads para a pasta Grimsweeper_empty? Eles mantêm suas pastas e você pode devolvê-los quando quiser.",
 'fr':"Retirer {1} {1:package vide|packages vides} de Downloads vers le dossier Grimsweeper_empty ? Ils gardent leurs dossiers et vous pourrez les remettre à tout moment.",
 'de':"{1} {1:leeres Package|leere Packages} aus Downloads in den Ordner Grimsweeper_empty verschieben? Sie behalten ihre Ordner, und du kannst sie jederzeit zurücklegen.",
 'it':"Spostare {1} {1:package vuoto|package vuoti} da Downloads alla cartella Grimsweeper_empty? Mantengono le loro cartelle e puoi rimetterli quando vuoi."}),
(r"^Moving (\d+) of (\d+)\.\.\.$",{'es':"Moviendo {1} de {2}...",'pt':"Movendo {1} de {2}...",'fr':"Déplacement {1} sur {2}...",'de':"Verschiebe {1} von {2}...",'it':"Sposto {1} di {2}..."}),
(r"^(\d+) moved out(, (\d+) could not be moved \(see the message under each one\))?\.$",{
 'es':"{1} {1:sacado|sacados}{?2:, {3} no se {3:pudo|pudieron} mover (mira el mensaje debajo de cada uno)}.",
 'pt':"{1} {1:retirado|retirados}{?2:, {3} não {3:pôde|puderam} ser {3:movido|movidos} (veja a mensagem abaixo de cada um)}.",
 'fr':"{1} {1:retiré|retirés}{?2:, {3} n'{3:a|ont} pas pu être {3:déplacé|déplacés} (voir le message sous chacun)}.",
 'de':"{1} herausgenommen{?2:, {3} {3:konnte|konnten} nicht verschoben werden (siehe die Meldung unter jedem Eintrag)}.",
 'it':"{1} {1:tolto|tolti}{?2:, {3} non {3:è stato spostato|sono stati spostati} (vedi il messaggio sotto ciascuno)}."}),
(r"^(\d+) files? added(, (\d+) already in Downloads and kept as (it was|they were)( \((.*)\))?)?\. Archive moved to (.+)\.$",{
 'es':"{1} {1:archivo agregado|archivos agregados}{?2:, {3} {3:ya estaba en Downloads y se quedó como estaba|ya estaban en Downloads y se quedaron como estaban}{?5: ({6})}}. Comprimido movido a {7}.",
 'pt':"{1} {1:arquivo adicionado|arquivos adicionados}{?2:, {3} já {3:estava|estavam} no Downloads e {3:ficou como estava|ficaram como estavam}{?5: ({6})}}. Arquivo compactado movido para {7}.",
 'fr':"{1} {1:fichier ajouté|fichiers ajoutés}{?2:, {3} déjà dans Downloads et {3:laissé tel quel|laissés tels quels}{?5: ({6})}}. Archive déplacée vers {7}.",
 'de':"{1} {1:Datei|Dateien} hinzugefügt{?2:, {3} schon in Downloads und unverändert gelassen{?5: ({6})}}. Archiv verschoben nach {7}.",
 'it':"{1} {1:file aggiunto|file aggiunti}{?2:, {3} già in Downloads e {3:lasciato com'era|lasciati com'erano}{?5: ({6})}}. Archivio spostato in {7}."}),
(r"^Unzip all \((\d+)\)$",{'es':"Descomprimir todo ({1})",'pt':"Descompactar tudo ({1})",'fr':"Tout décompresser ({1})",'de':"Alle entpacken ({1})",'it':"Estrai tutto ({1})"}),
(r"^Unzip (\d+) archives? where (it is|they are)\? Files you already have are never replaced, and each archive is moved to the Grimsweeper_rars folder afterwards\.$",{
 'es':"¿Descomprimir {1} {1:archivo comprimido donde está|archivos comprimidos donde están}? Los archivos que ya tienes nunca se reemplazan, y cada comprimido se mueve después a la carpeta Grimsweeper_rars.",
 'pt':"Descompactar {1} {1:arquivo compactado onde ele está|arquivos compactados onde estão}? Arquivos que você já tem nunca são substituídos, e cada arquivo compactado é movido depois para a pasta Grimsweeper_rars.",
 'fr':"Décompresser {1} {1:archive à son emplacement|archives à leur emplacement} ? Les fichiers que vous avez déjà ne sont jamais remplacés, et chaque archive est ensuite déplacée dans le dossier Grimsweeper_rars.",
 'de':"{1} {1:Archiv|Archive} an Ort und Stelle entpacken? Vorhandene Dateien werden nie ersetzt, und jedes Archiv wird danach in den Ordner Grimsweeper_rars verschoben.",
 'it':"Estrarre {1} {1:archivio dove si trova|archivi dove si trovano}? I file che hai già non vengono mai sostituiti, e ogni archivio viene poi spostato nella cartella Grimsweeper_rars."}),
(r"^Unzipping (\d+) of (\d+)\.\.\.$",{'es':"Descomprimiendo {1} de {2}...",'pt':"Descompactando {1} de {2}...",'fr':"Décompression {1} sur {2}...",'de':"Entpacke {1} von {2}...",'it':"Estraggo {1} di {2}..."}),
(r"^(\d+) unzipped(, (\d+) could not be unzipped \(see the message under each one\))?\. Press \"Scan again\" to check the new files\.$",{
 'es':"{1} {1:descomprimido|descomprimidos}{?2:, {3} no se {3:pudo|pudieron} descomprimir (mira el mensaje debajo de cada uno)}. Presiona \"Escanear de nuevo\" para revisar los archivos nuevos.",
 'pt':"{1} {1:descompactado|descompactados}{?2:, {3} não {3:pôde|puderam} ser {3:descompactado|descompactados} (veja a mensagem abaixo de cada um)}. Clique em \"Verificar de novo\" para conferir os arquivos novos.",
 'fr':"{1} {1:décompressée|décompressées}{?2:, {3} n'{3:a|ont} pas pu être {3:décompressée|décompressées} (voir le message sous chacune)}. Cliquez sur « Analyser à nouveau » pour vérifier les nouveaux fichiers.",
 'de':"{1} entpackt{?2:, {3} {3:konnte|konnten} nicht entpackt werden (siehe die Meldung unter jedem Eintrag)}. Klicke auf „Erneut prüfen“, um die neuen Dateien zu prüfen.",
 'it':"{1} {1:estratto|estratti}{?2:, {3} non {3:è stato estratto|sono stati estratti} (vedi il messaggio sotto ciascuno)}. Premi \"Scansiona di nuovo\" per controllare i nuovi file."}),
(r"^Pack moved to (.+)\.$",{'es':"Pack movido a {1}.",'pt':"Pack movido para {1}.",'fr':"Pack déplacé vers {1}.",'de':"Pack verschoben nach {1}.",'it':"Pack spostato in {1}."}),
(r"^(\d+) new files?(: (.*))?\. Pack moved to (.+)\.$",{'es':"{1} {1:archivo nuevo|archivos nuevos}{?2:: {e3}}. Pack movido a {4}.",'pt':"{1} {1:arquivo novo|arquivos novos}{?2:: {e3}}. Pack movido para {4}.",'fr':"{1} {1:nouveau fichier|nouveaux fichiers}{?2: : {e3}}. Pack déplacé vers {4}.",'de':"{1} neue {1:Datei|Dateien}{?2:: {e3}}. Pack verschoben nach {4}.",'it':"{1} {1:file nuovo|file nuovi}{?2:: {e3}}. Pack spostato in {4}."}),
(r"^(\d+) packages? moved next to where the pack was \((.*)\)$",{'es':"{1} {1:package movido|packages movidos} junto a donde estaba el pack ({2})",'pt':"{1} {1:package movido|packages movidos} para junto de onde estava o pack ({2})",'fr':"{1} {1:package déplacé|packages déplacés} à côté de l'emplacement du pack ({2})",'de':"{1} {1:Package|Packages} neben den Ort des Packs verschoben ({2})",'it':"{1} package {1:spostato|spostati} accanto a dove si trovava il pack ({2})"}),
(r"^(\d+) packages? left loose in Downloads$",{'es':"{1} {1:package suelto|packages sueltos} en Downloads",'pt':"{1} {1:package solto|packages soltos} no Downloads",'fr':"{1} {1:package laissé|packages laissés} en vrac dans Downloads",'de':"{1} {1:Package|Packages} lose in Downloads gelassen",'it':"{1} package {1:lasciato sciolto|lasciati sciolti} in Downloads"}),
(r"^(\d+) in (Teleport|LotCatalog|SavedSims)$",{'es':"{1} en {2}",'pt':"{1} em {2}",'fr':"{1} dans {2}",'de':"{1} in {2}",'it':"{1} in {2}"}),
(r"^could not move the file \((.*)\)\. Is the game or another program using it\?$",{'es':"no se pudo mover el archivo ({1}). ¿El juego u otro programa lo está usando?",'pt':"não foi possível mover o arquivo ({1}). O jogo ou outro programa está usando?",'fr':"impossible de déplacer le fichier ({1}). Le jeu ou un autre programme l'utilise-t-il ?",'de':"die Datei konnte nicht verschoben werden ({1}). Nutzt das Spiel oder ein anderes Programm sie?",'it':"impossibile spostare il file ({1}). Il gioco o un altro programma lo sta usando?"}),
(r"^(\d+) mod\(s\) are still waiting in the current folder\. Put them back first, then change the folder\.$",{'es':"{1} {1:mod sigue esperando|mods siguen esperando} en la carpeta actual. Primero regrésalos y luego cambia la carpeta.",'pt':"{1} {1:mod ainda está esperando|mods ainda estão esperando} na pasta atual. Devolva-os primeiro e depois mude a pasta.",'fr':"{1} {1:mod attend encore|mods attendent encore} dans le dossier actuel. Remettez-les d'abord, puis changez de dossier.",'de':"{1} {1:Mod wartet|Mods warten} noch im aktuellen Ordner. Lege sie zuerst zurück und ändere dann den Ordner.",'it':"{1} {1:mod è ancora in attesa|mod sono ancora in attesa} nella cartella attuale. Rimettile prima e poi cambia cartella."}),
(r"^could not unpack this zip \((.*)\)\. It may be damaged, download it again$",{'es':"no se pudo descomprimir este zip ({1}). Puede estar dañado, descárgalo de nuevo",'pt':"não foi possível descompactar este zip ({1}). Pode estar danificado, baixe de novo",'fr':"impossible de décompresser ce zip ({1}). Il est peut-être endommagé, téléchargez-le à nouveau",'de':"dieses Zip konnte nicht entpackt werden ({1}). Es ist vielleicht beschädigt, lade es neu herunter",'it':"impossibile estrarre questo zip ({1}). Potrebbe essere danneggiato, scaricalo di nuovo"}),
(r"^(\d+) files were unpacked, then: (.*)$",{'es':"{1} archivos se descomprimieron, y luego: {t2}",'pt':"{1} arquivos foram descompactados, e depois: {t2}",'fr':"{1} fichiers ont été décompressés, puis : {t2}",'de':"{1} Dateien wurden entpackt, dann: {t2}",'it':"{1} file sono stati estratti, poi: {t2}"}),
(r"^unpacked, but could not move the archive \((.*)\)\. Is it open in another program\?$",{'es':"se descomprimió, pero no se pudo mover el comprimido ({1}). ¿Está abierto en otro programa?",'pt':"descompactado, mas não foi possível mover o arquivo compactado ({1}). Ele está aberto em outro programa?",'fr':"décompressé, mais impossible de déplacer l'archive ({1}). Est-elle ouverte dans un autre programme ?",'de':"entpackt, aber das Archiv konnte nicht verschoben werden ({1}). Ist es in einem anderen Programm geöffnet?",'it':"estratto, ma impossibile spostare l'archivio ({1}). È aperto in un altro programma?"}),
(r"^to unpack (\S+) files I need 7-Zip \(free at 7-zip\.org\) or WinRAR\. Zip files always work$",{'es':"para descomprimir archivos {1} necesito 7-Zip (gratis en 7-zip.org) o WinRAR. Los zip siempre funcionan",'pt':"para descompactar arquivos {1} eu preciso do 7-Zip (grátis em 7-zip.org) ou do WinRAR. Arquivos zip sempre funcionam",'fr':"pour décompresser les fichiers {1}, il me faut 7-Zip (gratuit sur 7-zip.org) ou WinRAR. Les fichiers zip fonctionnent toujours",'de':"um {1}-Dateien zu entpacken, brauche ich 7-Zip (kostenlos auf 7-zip.org) oder WinRAR. Zip-Dateien gehen immer",'it':"per estrarre i file {1} mi serve 7-Zip (gratis su 7-zip.org) o WinRAR. I file zip funzionano sempre"}),
(r"^could not unpack it \((.*)\)\. The file may be damaged or need a password$",{'es':"no se pudo descomprimir ({1}). El archivo puede estar dañado o necesitar contraseña",'pt':"não foi possível descompactar ({1}). O arquivo pode estar danificado ou precisar de senha",'fr':"impossible de décompresser ({1}). Le fichier est peut-être endommagé ou protégé par un mot de passe",'de':"konnte nicht entpackt werden ({1}). Die Datei ist vielleicht beschädigt oder braucht ein Passwort",'it':"impossibile estrarre ({1}). Il file potrebbe essere danneggiato o richiedere una password"}),
(r"^could not place (.*) \((.*)\)$",{'es':"no se pudo colocar {1} ({2})",'pt':"não foi possível colocar {1} ({2})",'fr':"impossible de placer {1} ({2})",'de':"{1} konnte nicht abgelegt werden ({2})",'it':"impossibile posizionare {1} ({2})"}),
(r"^I could not find the Clean Installer program inside (.*)$",{'es':"No pude encontrar el programa Clean Installer dentro de {1}",'pt':"Não encontrei o programa Clean Installer dentro de {1}",'fr':"Je n'ai pas trouvé le programme Clean Installer dans {1}",'de':"Ich habe das Programm Clean Installer in {1} nicht gefunden",'it':"Non ho trovato il programma Clean Installer dentro {1}"}),
(r"^the Clean Installer folder no longer exists: (.*)$",{'es':"la carpeta del Clean Installer ya no existe: {1}",'pt':"a pasta do Clean Installer não existe mais: {1}",'fr':"le dossier du Clean Installer n'existe plus : {1}",'de':"der Clean-Installer-Ordner existiert nicht mehr: {1}",'it':"la cartella del Clean Installer non esiste più: {1}"}),
(r"^could not start the Clean Installer \((.*)\)$",{'es':"no se pudo abrir el Clean Installer ({1})",'pt':"não foi possível abrir o Clean Installer ({1})",'fr':"impossible de lancer le Clean Installer ({1})",'de':"der Clean Installer konnte nicht gestartet werden ({1})",'it':"impossibile avviare il Clean Installer ({1})"}),
(r"^could not move the pack \((.*)\)\. Is it still open in the Clean Installer\?$",{'es':"no se pudo mover el pack ({1}). ¿Sigue abierto en el Clean Installer?",'pt':"não foi possível mover o pack ({1}). Ele ainda está aberto no Clean Installer?",'fr':"impossible de déplacer le pack ({1}). Est-il encore ouvert dans le Clean Installer ?",'de':"das Pack konnte nicht verschoben werden ({1}). Ist es noch im Clean Installer geöffnet?",'it':"impossibile spostare il pack ({1}). È ancora aperto nel Clean Installer?"}),
("NUMBERED",None),
]
MON={'es':"ene feb mar abr may jun jul ago sep oct nov dic",'pt':"jan fev mar abr mai jun jul ago set out nov dez",'fr':"janv. févr. mars avr. mai juin juil. août sept. oct. nov. déc.",'de':"Jan. Feb. März Apr. Mai Juni Juli Aug. Sept. Okt. Nov. Dez.",'it':"gen feb mar apr mag giu lug ago set ott nov dic"}
~~~~

## i18n/engine2.js

SHA-256: `495108ab03b1f4191f1688685c2ae0980899379197d5255ce7e950566ceb79af`

~~~~javascript
(function(){
var LANGS=['en','es','pt','fr','de','it'];
var lang=window.GS_LANG||'en',sel=document.getElementById('gslang');
function persist(v){try{localStorage.setItem('gs-lang',v)}catch(e){}
if(window.LIVE&&window.TOKEN){return fetch('/api/lang',{method:'POST',headers:{'X-Token':TOKEN,'Content-Type':'application/json'},body:JSON.stringify({lang:v})}).catch(function(){})}
return Promise.resolve()}
if(sel){sel.value=lang;sel.addEventListener('change',function(){var v=sel.value;persist(v).then(function(){location.reload()})})}
window.GS_TR={tr:function(s){return s},lines:function(s){return s}};
var ALL=__DICT__;
if(lang==='en'||!ALL[lang]){document.documentElement.classList.remove('gs-wait');return}
var D=ALL[lang],D2={},MONS=__MON__,MON={};
var EN=['Jan','Feb','Mar','Apr','May','Jun','Jul','Aug','Sep','Oct','Nov','Dec'];
EN.forEach(function(m,i){MON[m]=(MONS[lang]||'').split(' ')[i]||m});
function lf(s){return s.charAt(0).toLowerCase()+s.slice(1)}
function nk(s){return lf(s).replace(/\.$/,'')}
Object.keys(D).forEach(function(k){D2[nk(k)]=D[k]});
function one(n){n=+n;return (lang==='fr'||lang==='pt')?n<2:n===1}
function each(s){return s.split(', ').map(function(x){return tr(x)}).join(', ')}
function splitTop(s){var d=0;for(var i=0;i<s.length;i++){var c=s.charAt(i);if(c==='{')d++;else if(c==='}')d--;else if(c==='|'&&!d)return[s.slice(0,i),s.slice(i+1)]}return[s,s]}
function part(s,m){var x,g;
if((x=s.match(/^([?!])(\d):([\s\S]*)$/))){g=m[+x[2]];var has=g!=null&&g!=='';return (x[1]==='?'?has:!has)?render(x[3],m):''}
if((x=s.match(/^(\d):([\s\S]*)$/))){var p=splitTop(x[2]);return render(one(m[+x[1]])?p[0]:p[1],m)}
if((x=s.match(/^t(\d)$/)))return tr(m[+x[1]]||'');
if((x=s.match(/^e(\d)$/)))return each(m[+x[1]]||'');
if((x=s.match(/^M(\d)$/)))return MON[m[+x[1]]]||m[+x[1]];
if(/^\d$/.test(s))return m[+s]==null?'':m[+s];
return '{'+s+'}'}
function render(t,m){var out='',i=0;while(i<t.length){var c=t.charAt(i);if(c!=='{'){out+=c;i++;continue}
var d=1,j=i+1;while(j<t.length&&d){var cj=t.charAt(j);if(cj==='{')d++;else if(cj==='}')d--;j++}
out+=part(t.slice(i+1,j-1),m);i=j}return out}
var RAW=__RULES__,R=[];
RAW.forEach(function(r){
if(r[0]==='FILELINE')R.push([/^- (.+) \(([^()]*)\)$/,function(m){var t=each(m[2]);return t===m[2]?null:'- '+m[1]+'  ('+t+')'}]);
else if(r[0]==='NUMBERED')R.push([/^(\d+)\. (.+)$/,function(m){var t=tr(m[2]);return t===m[2]?null:m[1]+'. '+t}]);
else{var tpl=r[1][lang];if(tpl!=null)R.push([r[0],function(m){return render(tpl,m)}])}});
function adj(core,out){if(out==null)return out;
var i=out.search(/[A-Za-zÀ-ÿ]/);
if(/^[A-Z]/.test(core)&&i>=0)out=out.slice(0,i)+out.charAt(i).toUpperCase()+out.slice(i+1);
var cEnd=/\.$/.test(core),oEnd=/[.!?]$/.test(out);
if(cEnd&&!oEnd)out+='.';
if(!cEnd&&/[^.]\.$/.test(out))out=out.slice(0,-1);
return out}
function rules(c){for(var i=0;i<R.length;i++){var m=c.match(R[i][0]);if(m){var o=R[i][1](m);if(o!=null)return o}}return null}
function look(core){if(D[core]!=null)return D[core];
var n=nk(core);if(D2[n]!=null)return adj(core,D2[n]);
var o=rules(core);if(o!=null)return o;
var c2=lf(core.replace(/\.$/,''));
if(c2!==core){o=rules(c2);if(o==null)o=rules(c2+'.');if(o!=null)return adj(core,o)}
return null}
function tr(s){if(!s)return s;var lead=s.match(/^\s*/)[0],trail=s.match(/\s*$/)[0];
var core=s.trim().replace(/\s+/g,' ');if(!core||!/[A-Za-z]/.test(core))return s;
var r=look(core);
if(r==null){var parts=core.split(/(?<=[.!?])\s+(?=["(A-Z])/);
if(parts.length>1){var outp=[],i=0;while(i<parts.length){var got=null,j;for(j=parts.length;j>i;j--){got=look(parts.slice(i,j).join(' '));if(got!=null)break}if(got==null){outp=null;break}outp.push(got);i=j}if(outp)r=outp.join(' ')}}
return r==null?s:lead+r+trail}
function skip(el){return !el||el.closest('script,style,textarea,td.id,#troot,.gskeep,#gslang')||el.classList.contains('f')}
function doAttrs(x){['placeholder','title'].forEach(function(a){var v=x.getAttribute(a);if(v&&x.__gsa!==v){var t=tr(v);x.__gsa=t;if(t!==v)x.setAttribute(a,t)}})}
function doNode(n){if(n.nodeType===3){if(n.__gs===n.nodeValue||skip(n.parentElement))return;var v=tr(n.nodeValue);n.__gs=v;if(v!==n.nodeValue)n.nodeValue=v;return}
if(n.nodeType!==1||n.closest('script,style'))return;doAttrs(n);
var w=document.createTreeWalker(n,NodeFilter.SHOW_TEXT|NodeFilter.SHOW_ELEMENT),x;
while((x=w.nextNode())){if(x.nodeType===3)doNode(x);else doAttrs(x)}}
doNode(document.body);
new MutationObserver(function(ms){ms.forEach(function(m){if(m.type==='characterData'||m.type==='attributes')doNode(m.target);else m.addedNodes.forEach(doNode)})}).observe(document.body,{subtree:true,childList:true,characterData:true,attributes:true,attributeFilter:['placeholder','title']});
var oc=window.confirm,oa=window.alert;
window.confirm=function(m){return oc.call(window,tr(String(m)))};
window.alert=function(m){return oa.call(window,tr(String(m)))};
window.GS_TR={tr:tr,lines:function(s){return s.split('\n').map(function(l){return tr(l)}).join('\n')}};
document.documentElement.classList.remove('gs-wait');
})();
~~~~

## i18n/build.py

SHA-256: `7b6a5fa9f473d4c35116532db040f6800e14833c60725b4945d88f76e7ec1cb5`

~~~~python
import json,re
exec(open('dict.py').read())
NEWER={'Close Grim Sweeper','Grim Sweeper is closed. You can close this tab now.'}  # added after the numbered lists
keys=[k for k in D if k not in NEWER]
ALL={'es':D}
for code,col in (('pt',1),('fr',2),('de',3),('it',4)):ALL[code]={}
for i in range(1,6):
    ns={}; exec(open(f'tr/c{i}.py').read(),ns)
    for r in ns['C']:
        for code,col in (('pt',1),('fr',2),('de',3),('it',4)): ALL[code][keys[r[0]]]=r[col]
EXTRA={
"Close Grim Sweeper":{'pt':"Fechar o Grim Sweeper",'fr':"Fermer Grim Sweeper",'de':"Grim Sweeper beenden",'it':"Chiudi Grim Sweeper"},
"Grim Sweeper is closed. You can close this tab now.":{'pt':"O Grim Sweeper está fechado. Já pode fechar esta aba.",'fr':"Grim Sweeper est fermé. Vous pouvez fermer cet onglet.",'de':"Grim Sweeper ist beendet. Du kannst diesen Tab jetzt schließen.",'it':"Grim Sweeper è chiuso. Ora puoi chiudere questa scheda."}}
for k,v in EXTRA.items():
    for code,t in v.items(): ALL[code][k]=t
ns={}; exec(open('rules.py').read(),ns)
parts=[]
for rx,t in ns['R']:
    if t is None: parts.append('["%s"]'%rx); continue
    assert '/' not in rx, rx
    parts.append('[/%s/,%s]'%(rx,json.dumps(t,ensure_ascii=False)))
rules='['+',\n'.join(parts)+']'
js=open('engine2.js').read().replace('__DICT__',json.dumps(ALL,ensure_ascii=False)).replace('__RULES__',rules).replace('__MON__',json.dumps(ns['MON'],ensure_ascii=False))
assert '`' not in js
go=open('/home/claude/s2scan/i18n.go').read()
st=go.index('{{define "i18njs"}}<script>\n')+len('{{define "i18njs"}}<script>\n'); en=go.index('</script>{{end}}`',st)
go=go[:st]+js+go[en:]
# picker options and accepted languages in the head script
go=go.replace('<option value="en">English</option><option value="es">Español</option></select>','<option value="en">English</option><option value="es">Español</option><option value="pt">Português (Brasil)</option><option value="fr">Français</option><option value="de">Deutsch</option><option value="it">Italiano</option></select>')
old_head=go[go.index('var GS_LANG=(function(){'):go.index('return v})();')]
new_head='''var GS_LANG=(function(){var L=['en','es','pt','fr','de','it'],v='';try{v=localStorage.getItem('gs-lang')||''}catch(e){}
if(L.indexOf(v)<0)v={{.Lang}};
if(L.indexOf(v)<0){var n=((navigator.language||'')+'').toLowerCase().slice(0,2);v=L.indexOf(n)>=0?n:'en'}
document.documentElement.lang=v;if(v!=='en')document.documentElement.classList.add('gs-wait');
setTimeout(function(){document.documentElement.classList.remove('gs-wait')},2500);'''
go=go.replace(old_head,new_head)
open('/home/claude/s2scan/i18n.go','w').write(go)
print('ok',len(go))
~~~~

## i18n/tr/c1.py

SHA-256: `e871889940d070bcc4a665bfb863c75072db4ebf09a6ed4f948eaef2dbeb4d5b`

~~~~python
C=[
(0,"um verificador da pasta Downloads do The Sims 2","un vérificateur du dossier Downloads des Sims 2","ein Prüfer für den Downloads-Ordner von Die Sims 2","un controllore della cartella Downloads di The Sims 2"),
(1,"Sul sul! Veja o que eu encontrei no seu Downloads.","Sul sul ! Voici ce que j'ai trouvé dans votre dossier Downloads.","Sul sul! Das habe ich in deinem Downloads-Ordner gefunden.","Sul sul! Ecco cosa ho trovato nella tua cartella Downloads."),
(2,"arquivos package","fichiers package","Package-Dateien","file package"),
(3,"tamanho total","taille totale","Gesamtgröße","dimensione totale"),
(4,"pastas","dossiers","Ordner","cartelle"),
(5,"recursos dentro deles","ressources à l'intérieur","Ressourcen darin","risorse al loro interno"),
(6,"coisas que vale a pena ver","choses à regarder","Dinge zum Anschauen","cose da controllare"),
(7,"Idioma","Langue","Sprache","Lingua"),
(8,"Escolha por onde começar:","Choisissez par où commencer :","Wähle, wo du anfangen willst:","Scegli da dove iniziare:"),
(9,"Arquivos danificados ou ilegíveis","Fichiers endommagés ou illisibles","Beschädigte oder unlesbare Dateien","File danneggiati o illeggibili"),
(10,"Arquivos incompletos","Fichiers incomplets","Unvollständige Dateien","File incompleti"),
(11,"Packages vazios","Packages vides","Leere Packages","Package vuoti"),
(12,"Arquivos feitos para outro jogo","Fichiers faits pour un autre jeu","Dateien für ein anderes Spiel","File fatti per un altro gioco"),
(13,"Ainda não instalados","Pas encore installés","Noch nicht installiert","Non ancora installati"),
(14,"Desativados ou com nome errado","Désactivés ou mal nommés","Deaktiviert oder falsch benannt","Disattivati o con nome sbagliato"),
(15,"Escondidos demais ou caminho longo demais","Trop profonds ou chemin trop long","Zu tief verschachtelt oder Pfad zu lang","Troppo in profondità o percorso troppo lungo"),
(16,"Arrumação","Rangement","Aufräumen","Pulizia"),
(17,"Conflitos entre mods","Conflits entre mods","Mod-Konflikte","Conflitti tra mod"),
(18,"Mesmo ID, mesmo nome de arquivo","Même ID, même nom de fichier","Gleiche ID, gleicher Dateiname","Stesso ID, stesso nome di file"),
(19,"Mesmo ID, nomes de arquivo parecidos","Même ID, noms de fichier proches","Gleiche ID, ähnliche Dateinamen","Stesso ID, nomi di file simili"),
(20,"Mesmo ID, nomes de arquivo diferentes","Même ID, noms de fichier différents","Gleiche ID, verschiedene Dateinamen","Stesso ID, nomi di file diversi"),
(21,"Conteúdo substituído por outro arquivo","Contenu remplacé par un autre fichier","Inhalt durch eine andere Datei ersetzt","Contenuto sostituito da un altro file"),
(22,"Arquivos idênticos","Fichiers identiques","Identische Dateien","File identici"),
(23,"Mesmo nome, conteúdo diferente","Même nom, contenu différent","Gleicher Name, anderer Inhalt","Stesso nome, contenuto diverso"),
(24,"Peças compartilhadas idênticas","Éléments partagés identiques","Identische gemeinsame Teile","Pezzi condivisi identici"),
(25,"Arquivos que ninguém está cuidando: danificados, não lidos ou abandonados.","Des fichiers dont personne ne s'occupe : endommagés, non lus ou laissés de côté.","Dateien, um die sich niemand kümmert: beschädigt, ungelesen oder zurückgelassen.","File di cui nessuno si occupa: danneggiati, non letti o abbandonati."),
(26,"Mods e conteúdos que não sabem se comportar juntos. Ela já percebeu.","Des mods et contenus qui ne savent pas se tenir ensemble. Elle l'a remarqué.","Mods und Inhalte, die sich nicht vertragen. Sie hat es bemerkt.","Mod e contenuti che non sanno comportarsi insieme. Lei se n'è accorta."),
(27,"Hora de dar tchau para as cópias extras.","Il est temps de dire au revoir aux copies en trop.","Zeit, den überzähligen Kopien Tschüss zu sagen.","È ora di salutare le copie in più."),
(28,"Ele leva um mod para testes. Diferente do de verdade, ele devolve.","Il emporte un mod pour des tests. Contrairement au vrai, il le rapporte.","Er nimmt einen Mod zum Testen mit. Anders als der echte bringt er ihn zurück.","Si porta via un mod per i test. A differenza di quello vero, lo riporta."),
(29,"Tem algo pegando fogo no seu jogo? Descreva e leve o problema para um chat de IA.","Quelque chose brûle dans votre jeu ? Décrivez-le et apportez le problème à un chat d'IA.","Brennt etwas in deinem Spiel? Beschreib es und bring das Problem zu einem KI-Chat.","Qualcosa va a fuoco nel tuo gioco? Descrivilo e porta il problema a una chat di IA."),
(30,"Filtrar por nome de arquivo ou pasta...","Filtrer par nom de fichier ou de dossier...","Nach Datei- oder Ordnernamen filtern...","Filtra per nome di file o cartella..."),
(31,"Ocultar revisados","Masquer les vérifiés","Geprüfte ausblenden","Nascondi controllati"),
(32,"Limpar todas as marcações","Effacer toutes les coches","Alle Haken entfernen","Togli tutti i segni"),
(33,"Recolher tudo","Tout replier","Alle einklappen","Comprimi tutto"),
(34,"Expandir tudo","Tout déplier","Alle ausklappen","Espandi tutto"),
(35,"Seu navegador não está salvando as marcações deste arquivo, elas vão sumir quando você fechá-lo.","Votre navigateur n'enregistre pas les coches de ce fichier, elles seront effacées à la fermeture.","Dein Browser speichert die Haken für diese Datei nicht, sie verschwinden beim Schließen.","Il tuo browser non salva i segni di questo file, spariranno quando lo chiudi."),
(36,"Revisado","Vérifié","Geprüft","Controllato"),
(37,"tudo revisado","tout vérifié","alles geprüft","tutto controllato"),
(38,"Limpar todas as marcações de Revisado deste relatório?","Effacer toutes les coches Vérifié de ce rapport ?","Alle Geprüft-Haken in diesem Bericht entfernen?","Togliere tutti i segni di Controllato da questo rapporto?"),
(39,"Clique para recolher ou expandir","Cliquez pour replier ou déplier","Klicken zum Ein- oder Ausklappen","Clicca per comprimere o espandere"),
(40,"O que fazer:","Que faire :","Was tun:","Cosa fare:"),
(41,"Nada encontrado. Tudo certo aqui.","Rien trouvé. Tout va bien ici.","Nichts gefunden. Hier ist alles in Ordnung.","Niente trovato. Qui è tutto a posto."),
(42,"carrega por último, provavelmente vence","chargé en dernier, gagne probablement","lädt zuletzt, gewinnt wahrscheinlich","carica per ultimo, probabilmente vince"),
(43,"idêntico","identique","identisch","identico"),
(44,"diferente","différent","unterschiedlich","diverso"),
]
~~~~

## i18n/tr/c2.py

SHA-256: `352782fcccb2057392024959b8ec81576eb26217d7f83b02f780468b825c80d0`

~~~~python
C=[
(45,"Estes não são arquivos package válidos. O jogo não consegue usá-los, e um arquivo danificado pode deixar o carregamento lento ou causar travamentos.","Ce ne sont pas des fichiers package valides. Le jeu ne peut pas les utiliser, et un fichier endommagé peut ralentir le chargement ou provoquer des plantages.","Das sind keine gültigen Package-Dateien. Das Spiel kann sie nicht nutzen, und eine beschädigte Datei kann das Laden verlangsamen oder Abstürze verursachen.","Questi non sono file package validi. Il gioco non può usarli, e un file danneggiato può rallentare il caricamento o causare crash."),
(46,"remova-os e baixe uma cópia nova.","supprimez-les et téléchargez une nouvelle copie.","entferne sie und lade eine neue Kopie herunter.","rimuovili e scarica una copia nuova."),
(47,"Falta uma parte do arquivo, geralmente por um download interrompido ou uma descompactação ruim.","Une partie du fichier manque, généralement à cause d'un téléchargement interrompu ou d'une mauvaise décompression.","Ein Teil der Datei fehlt, meist wegen eines abgebrochenen Downloads oder schlechten Entpackens.","Manca una parte del file, di solito per un download interrotto o un'estrazione fatta male."),
(48,"baixe-os de novo.","téléchargez-les à nouveau.","lade sie erneut herunter.","scaricali di nuovo."),
(49,"Parecem arquivos package normais, mas não há nada dentro deles. O jogo os abre, não encontra nada para usar e segue sem dizer nada, então aquilo para o que você os instalou (um substituto default, um objeto, um mod) nunca aparece. Isso geralmente significa que um download falhou, que um arquivo compactado não foi descompactado direito ou que o arquivo foi salvo vazio.","Ils ressemblent à des fichiers package normaux, mais ils sont vides. Le jeu les ouvre, n'y trouve rien et continue sans rien dire, donc ce pour quoi vous les avez installés (un remplacement par défaut, un objet, un mod) n'apparaît jamais. En général, un téléchargement a échoué, une archive a été mal décompressée ou le fichier a été enregistré vide.","Sie sehen aus wie normale Package-Dateien, aber es ist nichts darin. Das Spiel öffnet sie, findet nichts und macht wortlos weiter, also taucht das, wofür du sie installiert hast (ein Default-Ersatz, ein Objekt, ein Mod), nie auf. Meist ist ein Download fehlgeschlagen, ein Archiv wurde nicht richtig entpackt oder die Datei wurde leer gespeichert.","Sembrano normali file package, ma dentro non c'è niente. Il gioco li apre, non trova nulla da usare e va avanti senza dire niente, quindi ciò per cui li hai installati (un sostituto default, un oggetto, una mod) non compare mai. Di solito significa che un download non è riuscito, che un archivio non è stato estratto bene o che il file è stato salvato vuoto."),
(50,"baixe-os de novo da página do criador. Objetos e substitutos costumam ter dezenas de KB ou mais, então uma cópia nova de só algumas centenas de bytes também está vazia. Nesse caso, descompacte o download primeiro ou tente outro navegador.","téléchargez-les à nouveau depuis la page du créateur. Les objets et remplacements font en général des dizaines de Ko ou plus, donc une nouvelle copie de quelques centaines d'octets est vide elle aussi. Dans ce cas, décompressez d'abord le téléchargement ou essayez un autre navigateur.","lade sie erneut von der Seite des Erstellers herunter. Objekte und Ersatzdateien haben meist Dutzende KB oder mehr, also ist eine neue Kopie von nur ein paar hundert Bytes ebenfalls leer. Entpacke dann zuerst den Download oder versuch einen anderen Browser.","scaricali di nuovo dalla pagina del creatore. Oggetti e sostituti di solito pesano decine di KB o più, quindi una copia nuova di poche centinaia di byte è vuota anche lei. In quel caso estrai prima il download o prova un altro browser."),
(51,"baixe-os de novo da página do criador. Objetos e substitutos costumam ter dezenas de KB ou mais, então uma cópia nova de só algumas centenas de bytes também está vazia. Nesse caso, descompacte o download primeiro ou tente outro navegador. Os botões de mover colocam os arquivos vazios em","téléchargez-les à nouveau depuis la page du créateur. Les objets et remplacements font en général des dizaines de Ko ou plus, donc une nouvelle copie de quelques centaines d'octets est vide elle aussi. Dans ce cas, décompressez d'abord le téléchargement ou essayez un autre navigateur. Les boutons de déplacement mettent les fichiers vides dans","lade sie erneut von der Seite des Erstellers herunter. Objekte und Ersatzdateien haben meist Dutzende KB oder mehr, also ist eine neue Kopie von nur ein paar hundert Bytes ebenfalls leer. Entpacke dann zuerst den Download oder versuch einen anderen Browser. Die Verschieben-Knöpfe legen die leeren Dateien in","scaricali di nuovo dalla pagina del creatore. Oggetti e sostituti di solito pesano decine di KB o più, quindi una copia nuova di poche centinaia di byte è vuota anche lei. In quel caso estrai prima il download o prova un altro browser. I pulsanti per spostare mettono i file vuoti in"),
(52,", nas mesmas pastas que tinham no Downloads, e você pode devolvê-los quando quiser.",", dans les mêmes dossiers que dans Downloads, et vous pouvez les remettre à tout moment.",", in denselben Ordnern wie in Downloads, und du kannst sie jederzeit zurücklegen.",", nelle stesse cartelle che avevano in Downloads, e puoi rimetterli quando vuoi."),
(53,"The Sims 3 e The Sims 4 também usam arquivos .package, mas o The Sims 2 não consegue lê-los.","Les Sims 3 et Les Sims 4 utilisent aussi des fichiers .package, mais Les Sims 2 ne peuvent pas les lire.","Die Sims 3 und Die Sims 4 nutzen auch .package-Dateien, aber Die Sims 2 kann sie nicht lesen.","Anche The Sims 3 e The Sims 4 usano file .package, ma The Sims 2 non riesce a leggerli."),
(54,"tire-os da sua pasta Downloads do The Sims 2.","sortez-les de votre dossier Downloads des Sims 2.","nimm sie aus deinem Downloads-Ordner von Die Sims 2 heraus.","toglili dalla tua cartella Downloads di The Sims 2."),
(55,"Arquivos zip, rar, 7z e Sims2Pack não fazem nada enquanto estão no Downloads.","Les fichiers zip, rar, 7z et Sims2Pack ne font rien tant qu'ils restent dans Downloads.","Zip-, Rar-, 7z- und Sims2Pack-Dateien bewirken nichts, solange sie in Downloads liegen.","I file zip, rar, 7z e Sims2Pack non fanno niente finché restano in Downloads."),
(56,"descompacte-os, ou instale os Sims2Pack com o Clean Installer, e depois remova o arquivo compactado.","décompressez-les, ou installez les Sims2Pack avec le Clean Installer, puis supprimez l'archive.","entpacke sie oder installiere Sims2Pack-Dateien mit dem Clean Installer und entferne dann das Archiv.","estraili, o installa i Sims2Pack con il Clean Installer, poi rimuovi l'archivio."),
(57,"descompacte-os, ou instale os Sims2Pack com o Clean Installer, e depois remova o arquivo compactado. Os botões de descompactar abrem o arquivo compactado onde ele está, nunca substituem um arquivo que você já tem, e depois movem o arquivo compactado para","décompressez-les, ou installez les Sims2Pack avec le Clean Installer, puis supprimez l'archive. Les boutons de décompression ouvrent l'archive là où elle se trouve, ne remplacent jamais un fichier que vous avez déjà, puis déplacent l'archive vers","entpacke sie oder installiere Sims2Pack-Dateien mit dem Clean Installer und entferne dann das Archiv. Die Entpacken-Knöpfe entpacken ein Archiv genau dort, wo es liegt, ersetzen nie eine vorhandene Datei und verschieben das Archiv dann nach","estraili, o installa i Sims2Pack con il Clean Installer, poi rimuovi l'archivio. I pulsanti per estrarre aprono l'archivio proprio dove si trova, non sostituiscono mai un file che hai già e poi spostano l'archivio in"),
(58,", numa pasta com o mesmo nome da de origem. Para arquivos Sims2Pack, \"Instalar com o Clean Installer\" abre o pack no Sims2Pack Clean Installer: clique em Install uma vez e depois feche a janela. Em seguida o Grim Sweeper move os novos arquivos package para junto de onde estava o pack e guarda o pack em",", dans un dossier portant le même nom que celui d'origine. Pour les fichiers Sims2Pack, « Installer avec Clean Installer » ouvre le pack dans le Sims2Pack Clean Installer : cliquez une seule fois sur Install, puis fermez sa fenêtre. Grim Sweeper déplace ensuite les nouveaux fichiers package à côté de l'emplacement du pack et range le pack dans",", in einem Ordner mit demselben Namen wie dem ursprünglichen. Bei Sims2Pack-Dateien öffnet „Mit Clean Installer installieren“ das Pack im Sims2Pack Clean Installer: Klicke dort einmal auf Install und schließe dann das Fenster. Grim Sweeper verschiebt danach die neuen Package-Dateien neben den Ort des Packs und legt das Pack in",", in una cartella con lo stesso nome di quella di origine. Per i file Sims2Pack, \"Installa con Clean Installer\" apre il pack nel Sims2Pack Clean Installer: clicca una volta su Install, poi chiudi la finestra. Poi Grim Sweeper sposta i nuovi file package accanto a dove si trovava il pack e mette il pack in"),
(59,"Arquivos com a terminação repetida ou trocada, como .package.package ou .package.off. Arquivos que não terminam em .package não são carregados.","Fichiers dont l'extension est doublée ou modifiée, comme .package.package ou .package.off. Les fichiers qui ne finissent pas par .package ne sont pas chargés.","Dateien mit doppelter oder geänderter Endung, etwa .package.package oder .package.off. Dateien, die nicht auf .package enden, werden nicht geladen.","File con l'estensione ripetuta o cambiata, come .package.package o .package.off. I file che non finiscono in .package non vengono caricati."),
(60,"O jogo pode não ler arquivos que estão cinco ou mais pastas para dentro, e caminhos muito longos podem falhar no Windows.","Le jeu peut ne pas lire les fichiers situés à cinq dossiers de profondeur ou plus, et les chemins très longs peuvent échouer sous Windows.","Dateien fünf oder mehr Ordner tief werden vom Spiel eventuell nicht gelesen, und sehr lange Pfade können unter Windows scheitern.","Il gioco potrebbe non leggere i file che si trovano a cinque o più cartelle di profondità, e i percorsi molto lunghi possono fallire su Windows."),
(61,"mova-os para mais perto do topo do Downloads.","déplacez-les plus près du haut de Downloads.","verschiebe sie weiter nach oben in Downloads.","spostali più vicino alla cima di Downloads."),
(62,"Sobras inofensivas: arquivos de lixo do sistema e pastas vazias.","Restes inoffensifs : fichiers parasites du système et dossiers vides.","Harmlose Reste: System-Datenmüll und leere Ordner.","Avanzi innocui: file spazzatura del sistema e cartelle vuote."),
(63,"Dois ou mais arquivos mudam a mesma parte do comportamento do jogo, e as versões são diferentes. Só um pode ser usado, então parte do outro mod vai parar de funcionar sem avisar.","Deux fichiers ou plus modifient le même comportement du jeu, et leurs versions sont différentes. Un seul peut être utilisé, donc une partie de l'autre mod cessera de fonctionner sans prévenir.","Zwei oder mehr Dateien ändern dasselbe Spielverhalten, und ihre Versionen sind unterschiedlich. Nur eine kann genutzt werden, also hört ein Teil des anderen Mods still auf zu funktionieren.","Due o più file cambiano la stessa parte del comportamento del gioco, e le versioni sono diverse. Se ne può usare solo uno, quindi una parte dell'altra mod smetterà di funzionare senza avvisare."),
(64,"veja se os arquivos são duas versões do mesmo mod (fique com a mais nova) ou dois mods diferentes (veja as notas dos criadores sobre compatibilidade). Alguns mods são feitos para substituir outro de propósito, então nem tudo aqui é um problema.","vérifiez si les fichiers sont deux versions du même mod (gardez la plus récente) ou deux mods différents (consultez les notes des créateurs sur la compatibilité). Certains mods sont faits pour en remplacer un autre volontairement, donc tout ici n'est pas un problème.","prüfe, ob die Dateien zwei Versionen desselben Mods sind (behalte die neuere) oder zwei verschiedene Mods (lies die Hinweise der Ersteller zur Kompatibilität). Manche Mods überschreiben absichtlich einen anderen, also ist nicht jeder Eintrag hier ein Problem.","controlla se i file sono due versioni della stessa mod (tieni la più recente) o due mod diverse (leggi le note dei creatori sulla compatibilità). Alcune mod sono fatte apposta per sostituirne un'altra, quindi non tutto qui è un problema."),
(65,"Packages com exatamente o mesmo nome, em pastas diferentes, que têm o mesmo ID de objeto. Quase sempre é um download instalado duas vezes, ou uma versão antiga e uma nova. Só um pode aparecer no jogo.","Des packages portant exactement le même nom, dans des dossiers différents, avec le même ID d'objet. Presque toujours un même téléchargement installé deux fois, ou une ancienne et une nouvelle version. Un seul peut apparaître dans le jeu.","Packages mit genau demselben Dateinamen in verschiedenen Ordnern, die dieselbe Objekt-ID tragen. Fast immer ein doppelt installierter Download oder eine alte und eine neue Version. Nur eines kann im Spiel erscheinen.","Package con esattamente lo stesso nome, in cartelle diverse, che hanno lo stesso ID oggetto. Quasi sempre è un download installato due volte, o una versione vecchia e una nuova. Solo uno può comparire nel gioco."),
(66,"fique com uma cópia, a mais nova se forem diferentes.","gardez une copie, la plus récente si elles diffèrent.","behalte eine Kopie, die neueste, falls sie sich unterscheiden.","tieni una copia, la più recente se sono diverse."),
(67,"Procurando um arquivo que você tem duas vezes com o mesmo nome? Quando as duas cópias são exatamente iguais, elas aparecem em","Vous cherchez un fichier que vous avez en double sous le même nom ? Quand les deux copies sont exactement identiques, elles sont listées dans","Suchst du eine Datei, die du doppelt unter demselben Namen hast? Wenn beide Kopien genau gleich sind, stehen sie unter","Cerchi un file che hai due volte con lo stesso nome? Quando le due copie sono esattamente uguali compaiono in"),
(68,"ou em","ou dans","oder unter","o in"),
(69,"Packages com nomes relacionados que têm o mesmo ID de objeto, como um mod e sua v2, uma correção, uma cópia ou uma versão alternativa. Só um pode aparecer no jogo.","Des packages aux noms proches avec le même ID d'objet, comme un mod et sa v2, un correctif, une copie ou une version alternative. Un seul peut apparaître dans le jeu.","Packages mit verwandten Namen und derselben Objekt-ID, etwa ein Mod und seine v2, ein Fix, eine Kopie oder eine Alternativversion. Nur eines kann im Spiel erscheinen.","Package con nomi simili che hanno lo stesso ID oggetto, come una mod e la sua v2, una correzione, una copia o una versione alternativa. Solo uno può comparire nel gioco."),
(70,"provavelmente são versões da mesma coisa. Fique com a que você quiser.","ce sont probablement des versions d'une même chose. Gardez celle que vous voulez.","es sind wahrscheinlich Versionen derselben Sache. Behalte die, die du willst.","probabilmente sono versioni della stessa cosa. Tieni quella che vuoi."),
(71,"Packages cujos nomes não têm nada em comum, mas que têm o mesmo ID de objeto. O mais provável é que sejam objetos diferentes brigando por um ID: só um aparece no catálogo, ou os objetos trocam de lugar nos seus lotes.","Des packages aux noms sans rapport, mais avec le même ID d'objet. Ce sont très probablement des objets différents qui se disputent un ID : un seul apparaît dans le catalogue, ou des objets changent de place sur vos terrains.","Packages, deren Namen nichts gemeinsam haben, die aber dieselbe Objekt-ID tragen. Meist sind es verschiedene Objekte, die um eine ID streiten: Nur eines erscheint im Katalog, oder Objekte tauschen auf deinen Grundstücken die Plätze.","Package i cui nomi non hanno niente in comune ma che hanno lo stesso ID oggetto. Molto probabilmente sono oggetti diversi che litigano per un ID: solo uno compare nel catalogo, o gli oggetti si scambiano di posto nei tuoi lotti."),
(72,"decida qual objeto você quer e tire o outro.","décidez quel objet vous voulez et retirez l'autre.","entscheide, welches Objekt du willst, und nimm das andere heraus.","decidi quale oggetto vuoi e togli l'altro."),
(73,"Dois ou mais arquivos trazem a mesma malha, textura ou outra peça de conteúdo, mas diferente por dentro. O jogo usa só um deles. Isso é normal numa correção ou versão editada, e um problema quando é por acidente.","Deux fichiers ou plus contiennent le même maillage, la même texture ou un autre élément, mais avec un contenu différent. Le jeu n'en utilise qu'un. C'est normal pour un correctif ou une version modifiée, et un problème quand c'est accidentel.","Zwei oder mehr Dateien enthalten dasselbe Mesh, dieselbe Textur oder ein anderes Inhaltsteil mit unterschiedlichem Inhalt. Das Spiel nutzt nur eines davon. Bei einem Fix oder einer bearbeiteten Version ist das normal, aus Versehen ist es ein Problem.","Due o più file contengono la stessa mesh, texture o altro pezzo di contenuto, ma diverso all'interno. Il gioco ne usa solo uno. È normale per una correzione o una versione modificata, ed è un problema quando succede per sbaglio."),
(74,"se um arquivo for a versão corrigida ou mais nova do outro, normalmente dá para remover o mais antigo.","si un fichier est la version corrigée ou plus récente de l'autre, vous pouvez en général supprimer l'ancien.","wenn eine Datei die korrigierte oder neuere Version der anderen ist, kannst du die ältere meist entfernen.","se un file è la versione corretta o più recente dell'altro, di solito puoi rimuovere quello più vecchio."),
(75,"fique com uma cópia de cada grupo.","gardez une copie de chaque groupe.","behalte eine Kopie aus jeder Gruppe.","tieni una copia per ogni gruppo."),
(76,"fique com uma cópia de cada grupo. \"Manter um de cada\" deixa a cópia da última pasta e retira as outras para teste.","gardez une copie de chaque groupe. « Garder un de chaque » laisse la copie du dernier dossier et retire les autres pour test.","behalte eine Kopie aus jeder Gruppe. „Eins von jedem behalten“ lässt die Kopie im letzten Ordner und nimmt die anderen zum Testen heraus.","tieni una copia per ogni gruppo. \"Tieni uno per tipo\" lascia la copia dell'ultima cartella e toglie le altre per i test."),
(77,"Arquivos com o mesmo nome em pastas diferentes que não são iguais por dentro. Muitas vezes é uma versão antiga e uma nova do mesmo download.","Des fichiers du même nom dans des dossiers différents qui ne sont pas identiques à l'intérieur. Souvent une ancienne et une nouvelle version d'un même téléchargement.","Dateien mit demselben Namen in verschiedenen Ordnern, die innen nicht gleich sind. Oft eine alte und eine neue Version desselben Downloads.","File con lo stesso nome in cartelle diverse che non sono uguali all'interno. Spesso una versione vecchia e una nuova dello stesso download."),
(78,"compare datas e tamanhos, e fique com a versão que você quiser.","comparez les dates et les tailles, et gardez la version que vous voulez.","vergleiche Datum und Größe und behalte die Version, die du willst.","confronta date e dimensioni, e tieni la versione che vuoi."),
(79,"Arquivos diferentes que incluem exatamente a mesma peça, por exemplo uma malha incluída em mais de um download. Isso é inofensivo. Aparece aqui para você saber que os arquivos se sobrepõem.","Des fichiers différents qui contiennent exactement le même élément, par exemple un maillage inclus dans plusieurs téléchargements. C'est sans danger. C'est listé pour que vous sachiez que ces fichiers se chevauchent.","Verschiedene Dateien, die genau dasselbe Teil enthalten, etwa ein Mesh, das in mehreren Downloads steckt. Das ist harmlos. Es steht hier, damit du weißt, dass sich die Dateien überschneiden.","File diversi che includono esattamente lo stesso pezzo, per esempio una mesh inclusa in più di un download. È innocuo. È elencato perché tu sappia che i file si sovrappongono."),
]
~~~~

## i18n/tr/c3.py

SHA-256: `698e13cf9fe9e55e39e5801e613fa26150b82f0f54615bfeb27505fc90f62ba3`

~~~~python
C=[
(80,"Isto conflita com...? Cole o nome de um mod para ver se outro arquivo muda a mesma coisa.","Est-ce que ça entre en conflit avec... ? Collez le nom d'un mod pour voir si un autre fichier modifie la même chose.","Kollidiert das mit...? Füge den Namen eines Mods ein, um zu sehen, ob eine andere Datei dasselbe ändert.","Questo va in conflitto con...? Incolla il nome di una mod per vedere se un altro file cambia la stessa cosa."),
(81,"Cole um nome de arquivo, por exemplo: Sim Blender.package","Collez un nom de fichier, par exemple : Sim Blender.package","Füge einen Dateinamen ein, zum Beispiel: Sim Blender.package","Incolla un nome di file, per esempio: Sim Blender.package"),
(82,"Procurar conflitos","Chercher des conflits","Nach Konflikten suchen","Cerca conflitti"),
(83,"Como funciona","Comment ça marche","So funktioniert es","Come funziona"),
(84,"Cole ou digite o nome de um arquivo do seu Downloads. Serve o nome inteiro ou só uma parte, com ou sem \".package\" no final. Se vários arquivos corresponderem, escolha o certo na lista.","Collez ou tapez le nom d'un fichier de votre Downloads. Le nom complet ou une partie suffit, avec ou sans « .package » à la fin. Si plusieurs fichiers correspondent, choisissez le bon dans la liste.","Füge den Namen einer Datei aus deinem Downloads ein oder tippe ihn. Der ganze Name oder nur ein Teil reicht, mit oder ohne „.package“ am Ende. Passen mehrere Dateien, wähle die richtige aus der Liste.","Incolla o scrivi il nome di un file della tua Downloads. Va bene il nome intero o solo una parte, con o senza \".package\" alla fine. Se corrispondono più file, scegli quello giusto dall'elenco."),
(85,"Depois eu mostro todos os outros arquivos do seu Downloads que trazem a mesma peça do jogo: o mesmo comportamento, ID de objeto, malha ou textura. Para cada um você vê se as duas versões são diferentes (um conflito real) ou idênticas (inofensivo), qual arquivo carrega por último e provavelmente vence, e os nomes das peças compartilhadas quando elas têm nome.","Je montre ensuite tous les autres fichiers de votre Downloads qui contiennent le même élément du jeu : même comportement, même ID d'objet, même maillage ou même texture. Pour chacun, vous voyez si les deux versions sont différentes (un vrai conflit) ou identiques (sans danger), quel fichier est chargé en dernier et gagne probablement, et le nom des éléments partagés quand ils en ont un.","Dann zeige ich alle anderen Dateien in deinem Downloads, die dasselbe Teil des Spiels enthalten: dasselbe Verhalten, dieselbe Objekt-ID, dasselbe Mesh oder dieselbe Textur. Bei jeder siehst du, ob die beiden Versionen unterschiedlich (ein echter Konflikt) oder identisch (harmlos) sind, welche Datei zuletzt lädt und wahrscheinlich gewinnt, und die Namen der gemeinsamen Teile, falls sie einen haben.","Poi ti mostro tutti gli altri file della tua Downloads che contengono lo stesso pezzo del gioco: lo stesso comportamento, ID oggetto, mesh o texture. Per ognuno vedi se le due versioni sono diverse (un vero conflitto) o identiche (innocuo), quale file carica per ultimo e probabilmente vince, e i nomi dei pezzi condivisi quando ce l'hanno."),
(86,"Eu só comparo arquivos que estavam no Downloads durante esta verificação. Mods que você retirou para teste e os arquivos do próprio jogo não entram, então use \"Verificar de novo\" depois de mover coisas.","Je ne compare que les fichiers présents dans Downloads pendant cette analyse. Les mods retirés pour test et les fichiers du jeu lui-même ne sont pas inclus, alors utilisez « Analyser à nouveau » après avoir déplacé des fichiers.","Ich vergleiche nur Dateien, die bei dieser Prüfung in Downloads lagen. Zum Testen herausgenommene Mods und die eigenen Dateien des Spiels sind nicht dabei, also nutze „Erneut prüfen“, nachdem du etwas verschoben hast.","Confronto solo i file che erano in Downloads durante questa scansione. Le mod che hai tolto per i test e i file del gioco stesso non sono inclusi, quindi usa \"Scansiona di nuovo\" dopo aver spostato qualcosa."),
(87,"Conflito entre mods","Conflit entre mods","Mod-Konflikt","Conflitto tra mod"),
(88,"Outro arquivo muda o mesmo comportamento do jogo e as versões são diferentes. Só um pode funcionar.","Un autre fichier modifie le même comportement du jeu et les versions sont différentes. Un seul peut fonctionner.","Eine andere Datei ändert dasselbe Spielverhalten und die Versionen sind unterschiedlich. Nur eine kann funktionieren.","Un altro file cambia lo stesso comportamento del gioco e le versioni sono diverse. Solo uno può funzionare."),
(89,"Mesmo ID de objeto","Même ID d'objet","Gleiche Objekt-ID","Stesso ID oggetto"),
(90,"Estes arquivos usam o mesmo ID de objeto. Só um deles pode aparecer no jogo.","Ces fichiers utilisent le même ID d'objet. Un seul d'entre eux peut apparaître dans le jeu.","Diese Dateien nutzen dieselbe Objekt-ID. Nur eine davon kann im Spiel erscheinen.","Questi file usano lo stesso ID oggetto. Solo uno di loro può comparire nel gioco."),
(91,"Conteúdo substituído","Contenu remplacé","Inhalt ersetzt","Contenuto sostituito"),
(92,"Outro arquivo traz a mesma malha ou textura, mas diferente por dentro. Só uma é usada.","Un autre fichier contient le même maillage ou la même texture avec un contenu différent. Un seul est utilisé.","Eine andere Datei enthält dasselbe Mesh oder dieselbe Textur mit anderem Inhalt. Nur eines wird genutzt.","Un altro file contiene la stessa mesh o texture, ma diversa all'interno. Ne viene usata solo una."),
(93,"Mesmo nome, conteúdo diferente","Même nom, contenu différent","Gleicher Name, anderer Inhalt","Stesso nome, contenuto diverso"),
(94,"Outro arquivo tem este nome com conteúdo diferente. Um pode ser uma versão antiga.","Un autre fichier porte ce nom avec un contenu différent. L'un est peut-être une ancienne version.","Eine andere Datei hat diesen Namen mit anderem Inhalt. Eine davon ist vielleicht eine alte Version.","Un altro file ha questo nome con contenuto diverso. Uno potrebbe essere una versione vecchia."),
(95,"Cópia exata","Copie exacte","Exakte Kopie","Copia esatta"),
(96,"Uma cópia exata deste arquivo. Inofensiva, mas uma pode sair.","Une copie exacte de ce fichier. Sans danger, mais l'une peut partir.","Eine exakte Kopie dieser Datei. Harmlos, aber eine kann weg.","Una copia esatta di questo file. Innocua, ma una può andare via."),
(97,"Peças compartilhadas idênticas","Éléments partagés identiques","Identische gemeinsame Teile","Pezzi condivisi identici"),
(98,"Estes arquivos incluem exatamente as mesmas peças. Inofensivo.","Ces fichiers contiennent exactement les mêmes éléments. Sans danger.","Diese Dateien enthalten genau dieselben Teile. Harmlos.","Questi file includono esattamente gli stessi pezzi. Innocuo."),
(99,"Os arquivos têm exatamente o mesmo nome.","Les fichiers ont exactement le même nom.","Die Dateien haben genau denselben Namen.","I file hanno esattamente lo stesso nome."),
(100,"Os arquivos têm nomes parecidos, então provavelmente são versões do mesmo download.","Les fichiers ont des noms proches, ce sont donc probablement des versions d'un même téléchargement.","Die Dateien haben ähnliche Namen, also sind es wahrscheinlich Versionen desselben Downloads.","I file hanno nomi simili, quindi probabilmente sono versioni dello stesso download."),
(101,"Os arquivos têm nomes diferentes, então provavelmente são objetos diferentes.","Les fichiers ont des noms différents, ce sont donc probablement des objets différents.","Die Dateien haben verschiedene Namen, also sind es wahrscheinlich verschiedene Objekte.","I file hanno nomi diversi, quindi probabilmente sono oggetti diversi."),
(102,"Nenhum conflito encontrado.","Aucun conflit trouvé.","Kein Konflikt gefunden.","Nessun conflitto trovato."),
(103,"Nenhum outro arquivo do seu Downloads muda a mesma coisa que este.","Aucun autre fichier de votre Downloads ne modifie la même chose que celui-ci.","Keine andere Datei in deinem Downloads ändert dasselbe wie diese.","Nessun altro file della tua Downloads cambia la stessa cosa di questo."),
(104,"Sim.","Oui.","Ja.","Sì."),
(105,"Nenhum conflito real.","Aucun vrai conflit.","Kein echter Konflikt.","Nessun vero conflitto."),
(106,"Só foram encontradas sobreposições inofensivas.","Seulement des chevauchements sans danger.","Nur harmlose Überschneidungen gefunden.","Trovate solo sovrapposizioni innocue."),
(107,"Compartilhado com:","Partagé avec :","Gemeinsam mit:","Condiviso con:"),
(108,"Carrega por último e provavelmente vence:","Chargé en dernier et gagne probablement :","Lädt zuletzt und gewinnt wahrscheinlich:","Carica per ultimo e probabilmente vince:"),
(109,"Este arquivo carrega por último, então provavelmente vence.","Ce fichier est chargé en dernier, il gagne donc probablement.","Diese Datei lädt zuletzt, also gewinnt sie wahrscheinlich.","Questo file carica per ultimo, quindi probabilmente vince."),
(110,"Ver no relatório","Voir dans le rapport","Im Bericht anzeigen","Mostra nel rapporto"),
(111,"Nenhum arquivo package do seu Downloads tem","Aucun fichier package de votre Downloads ne contient","Keine Package-Datei in deinem Downloads hat","Nessun file package della tua Downloads ha"),
(112,"no nome. Tente uma parte menor do nome.","dans son nom. Essayez une partie plus courte du nom.","im Namen. Versuch einen kürzeren Teil des Namens.","nel nome. Prova una parte più corta del nome."),
(113,"Primeiro cole ou digite um nome de arquivo.","Collez ou tapez d'abord un nom de fichier.","Füge zuerst einen Dateinamen ein oder tippe ihn.","Prima incolla o scrivi un nome di file."),
(114,"Descreva o problema e eu escrevo uma mensagem pronta para um chat de IA, com o que esta verificação encontrou sobre ele.","Décrivez le problème et j'écris un message prêt pour un chat d'IA, avec ce que cette analyse a trouvé à ce sujet.","Beschreib das Problem, und ich schreibe eine fertige Nachricht für einen KI-Chat mit dem, was diese Prüfung dazu gefunden hat.","Descrivi il problema e ti scrivo un messaggio pronto per una chat di IA, con quello che questa scansione ha trovato al riguardo."),
(115,"Exemplo: instalei um substituto para o carro de polícia mas ele não muda","Exemple : j'ai installé un remplacement pour la voiture de police mais elle ne change pas","Beispiel: Ich habe einen Ersatz für das Polizeiauto installiert, aber es ändert sich nicht","Esempio: ho installato un sostituto per l'auto della polizia ma non cambia"),
(116,"Fazer um prompt para um chat de IA","Créer un prompt pour un chat d'IA","Einen Prompt für einen KI-Chat erstellen","Crea un prompt per una chat di IA"),
(117,"Seu prompt está pronto","Votre prompt est prêt","Dein Prompt ist fertig","Il tuo prompt è pronto"),
(118,"Preencha os espaços em \"Detalhes que só eu sei\" (dá para digitar direto na caixa), depois copie e cole num chat de IA. Uma captura de tela do problema também ajuda muito. Ele mostra só nomes de arquivos e pastas de dentro do Downloads, nunca seu nome de usuário ou caminhos completos.","Remplissez les blancs sous « Détails que je suis seul à connaître » (vous pouvez écrire directement dans le cadre), puis copiez-le et collez-le dans un chat d'IA. Une capture d'écran du problème aide beaucoup aussi. Il ne montre que des noms de fichiers et de dossiers à l'intérieur de Downloads, jamais votre nom d'utilisateur ni des chemins complets.","Füll die Lücken unter „Details, die nur ich kenne“ aus (du kannst direkt ins Feld tippen), kopiere ihn dann und füge ihn in einen KI-Chat ein. Ein Screenshot des Problems hilft auch sehr. Er zeigt nur Datei- und Ordnernamen innerhalb von Downloads, nie deinen Benutzernamen oder vollständige Pfade.","Compila gli spazi sotto \"Dettagli che so solo io\" (puoi scrivere direttamente nel riquadro), poi copialo e incollalo in una chat di IA. Anche uno screenshot del problema aiuta molto. Mostra solo nomi di file e cartelle dentro Downloads, mai il tuo nome utente o percorsi completi."),
(119,"Copiar prompt","Copier le prompt","Prompt kopieren","Copia prompt"),
(120,"Nossa sugestão:","Notre suggestion :","Unser Tipp:","Il nostro consiglio:"),
(121,"cole o prompt no Claude e escolha o modelo Fable. Qualquer chat de IA pode servir, e nenhum está sempre certo, então trate a resposta como um conselho: teste uma mudança tirando um arquivo do Downloads, nunca apagando.","collez le prompt dans Claude et choisissez le modèle Fable. N'importe quel chat d'IA peut convenir, et aucun n'a toujours raison, alors prenez la réponse comme un conseil : testez un changement en sortant un fichier de Downloads, jamais en le supprimant.","füge den Prompt in Claude ein und wähle das Modell Fable. Jeder KI-Chat kann funktionieren, und keiner hat immer recht, also sieh die Antwort als Rat: Teste eine Änderung, indem du eine Datei aus Downloads herausnimmst, nie indem du sie löschst.","incolla il prompt in Claude e scegli il modello Fable. Qualsiasi chat di IA può andare bene, e nessuna ha sempre ragione, quindi prendi la risposta come un consiglio: prova una modifica togliendo un file da Downloads, mai cancellandolo."),
(122,"Escreva com suas palavras o que está dando errado e mencione o item ou o criador. Eu pego as palavras importantes e procuro arquivos, pastas e objetos no seu Downloads com esses nomes.","Décrivez avec vos mots ce qui ne va pas et mentionnez l'objet ou le créateur. Je repère les mots importants et cherche des fichiers, dossiers et objets de votre Downloads portant ces noms.","Schreib mit deinen Worten, was schiefläuft, und nenn das Objekt oder den Ersteller. Ich suche die wichtigen Wörter heraus und finde Dateien, Ordner und Objekte in deinem Downloads mit diesen Namen.","Scrivi con parole tue cosa non va e cita l'oggetto o il creatore. Prendo le parole importanti e cerco file, cartelle e oggetti nella tua Downloads con quei nomi."),
(123,"Depois eu escrevo uma mensagem que você pode colar num chat de IA. Ela traz seu problema, o que esta verificação encontrou nos arquivos correspondentes e os dados de cada um: tamanho, para qual jogo é, os objetos dentro com seus IDs e o modelo que usam. Também tem alguns espaços para coisas que só você sabe, como quando o problema acontece e o que você instalou.","J'écris ensuite un message à coller dans un chat d'IA. Il contient votre problème, ce que cette analyse a trouvé pour les fichiers correspondants, et les détails de chacun : taille, jeu concerné, objets à l'intérieur avec leurs ID et modèle utilisé. Il a aussi quelques blancs pour ce que vous seul savez, comme quand le problème survient et ce que vous avez installé.","Dann schreibe ich eine Nachricht, die du in einen KI-Chat einfügen kannst. Sie enthält dein Problem, was diese Prüfung bei den passenden Dateien gefunden hat, und die Fakten zu jeder: Größe, für welches Spiel, die Objekte darin mit ihren IDs und das verwendete Modell. Außerdem hat sie ein paar Lücken für Dinge, die nur du weißt, etwa wann das Problem auftritt und was du installiert hast.","Poi scrivo un messaggio che puoi incollare in una chat di IA. Contiene il tuo problema, quello che questa scansione ha trovato nei file corrispondenti e i dati di ognuno: dimensione, per quale gioco è, gli oggetti dentro con i loro ID e il modello che usano. Ha anche qualche spazio per le cose che sai solo tu, come quando succede il problema e cosa hai installato."),
(124,"Eu trabalho offline comparando palavras, então se o prompt não listar arquivos correspondentes, tente o nome do criador ou parte do nome real do arquivo e clique no botão de novo.","Je travaille hors ligne en comparant des mots : si le prompt ne liste aucun fichier correspondant, essayez le nom du créateur ou une partie du vrai nom du fichier et cliquez à nouveau sur le bouton.","Ich arbeite offline und vergleiche Wörter. Wenn der Prompt keine passenden Dateien zeigt, versuch den Namen des Erstellers oder einen Teil des echten Dateinamens und drück den Knopf erneut.","Lavoro offline confrontando parole, quindi se il prompt non elenca file corrispondenti, prova con il nome del creatore o con parte del nome reale del file e premi di nuovo il pulsante."),
(125,"Primeiro descreva o problema.","Décrivez d'abord le problème.","Beschreib zuerst das Problem.","Prima descrivi il problema."),
(126,"Não consegui identificar o nome de um item ou criador. Adicione uma ou duas palavras que estariam no nome do arquivo.","Je n'ai pas pu repérer le nom d'un objet ou d'un créateur. Ajoutez un ou deux mots qui seraient dans le nom du fichier.","Ich konnte keinen Objekt- oder Erstellernamen erkennen. Füge ein oder zwei Wörter hinzu, die im Dateinamen stehen würden.","Non sono riuscito a riconoscere il nome di un oggetto o di un creatore. Aggiungi una o due parole che sarebbero nel nome del file."),
(127,"Nenhum arquivo correspondente encontrado","Aucun fichier correspondant trouvé","Keine passende Datei gefunden","Nessun file corrispondente trovato"),
(128,"Nada no seu Downloads tem estas palavras no nome de um arquivo, pasta ou objeto:","Rien dans votre Downloads n'a ces mots dans un nom de fichier, de dossier ou d'objet :","Nichts in deinem Downloads hat diese Wörter in einem Datei-, Ordner- oder Objektnamen:","Niente nella tua Downloads ha queste parole nel nome di un file, cartella o oggetto:"),
(129,"Talvez o download nem esteja nesta pasta Downloads, ou tenha um nome bem diferente. Tente o nome do criador ou parte do nome real do arquivo.","Le téléchargement n'est peut-être pas du tout dans ce dossier Downloads, ou porte un nom très différent. Essayez le nom du créateur ou une partie du vrai nom du fichier.","Der Download liegt vielleicht gar nicht in diesem Downloads-Ordner oder heißt ganz anders. Versuch den Namen des Erstellers oder einen Teil des echten Dateinamens.","Il download potrebbe non essere affatto in questa cartella Downloads, o avere un nome molto diverso. Prova con il nome del creatore o con parte del nome reale del file."),
(130,"Se você instalou como zip ou Sims2Pack, veja a seção \"Ainda não instalados\".","Si vous l'avez installé en zip ou en Sims2Pack, regardez la section « Pas encore installés ».","Wenn du es als Zip oder Sims2Pack installiert hast, sieh im Abschnitt „Noch nicht installiert“ nach.","Se l'hai installato come zip o Sims2Pack, guarda la sezione \"Non ancora installati\"."),
(131,"Causas prováveis","Causes probables","Wahrscheinliche Ursachen","Cause probabili"),
(132,"A verificação","L'analyse","Die Prüfung","La scansione"),
(133,"não encontrou nada de errado","n'a rien trouvé d'anormal","hat nichts Falsches gefunden","non ha trovato niente di sbagliato"),
(134,"Carrega por cima dele:","Chargé par-dessus :","Lädt darüber:","Carica sopra di lui:"),
(135,"Outro arquivo:","Autre fichier :","Andere Datei:","Altro file:"),
(136,"Outros arquivos:","Autres fichiers :","Andere Dateien:","Altri file:"),
(137,"sem resultados","aucun constat","keine Befunde","nessun risultato"),
(138,"Também vale a pena ver","À vérifier aussi","Auch einen Blick wert","Vale la pena controllare anche"),
(139,"Copiado. Cole no seu chat de IA. Sugerimos o Claude com o modelo Fable.","Copié. Collez-le dans votre chat d'IA. Nous suggérons Claude avec le modèle Fable.","Kopiert. Füge ihn in deinen KI-Chat ein. Wir empfehlen Claude mit dem Modell Fable.","Copiato. Incollalo nella tua chat di IA. Ti consigliamo Claude con il modello Fable."),
(140,"Copiado. Cole no seu chat de IA.","Copié. Collez-le dans votre chat d'IA.","Kopiert. Füge ihn in deinen KI-Chat ein.","Copiato. Incollalo nella tua chat di IA."),
(141,"Pressione Ctrl+C para copiar o texto selecionado.","Appuyez sur Ctrl+C pour copier le texte sélectionné.","Drück Strg+C, um den markierten Text zu kopieren.","Premi Ctrl+C per copiare il testo selezionato."),
]
~~~~

## i18n/tr/c4.py

SHA-256: `f60cc25e2557639154e47fe50b613718ae9ca174fa20b4c88d20a82da674cf35`

~~~~python
C=[
(142,"Este arquivo está incompleto, então o jogo pode carregar só uma parte dele.","Ce fichier est incomplet, le jeu n'en charge donc peut-être qu'une partie.","Diese Datei ist unvollständig, also lädt das Spiel vielleicht nur einen Teil davon.","Questo file è incompleto, quindi il gioco potrebbe caricarne solo una parte."),
(143,"Este arquivo está vazio por dentro, então o jogo não carrega nada dele. Baixe de novo.","Ce fichier est vide à l'intérieur, le jeu n'en charge donc rien. Téléchargez-le à nouveau.","Diese Datei ist innen leer, also lädt das Spiel nichts daraus. Lade sie erneut herunter.","Questo file è vuoto all'interno, quindi il gioco non ne carica nulla. Scaricalo di nuovo."),
(144,"Este arquivo foi feito para outro jogo The Sims. O The Sims 2 o ignora.","Ce fichier a été fait pour un autre jeu Sims. Les Sims 2 l'ignorent.","Diese Datei wurde für ein anderes Sims-Spiel gemacht. Die Sims 2 ignoriert sie.","Questo file è stato fatto per un altro gioco The Sims. The Sims 2 lo ignora."),
(145,"Isto ainda é um arquivo compactado. O jogo nunca carregou o que tem dentro.","C'est encore une archive. Le jeu n'a jamais chargé ce qu'elle contient.","Das ist noch ein Archiv. Das Spiel hat den Inhalt nie geladen.","Questo è ancora un archivio. Il gioco non ha mai caricato quello che c'è dentro."),
(146,"O nome não termina em .package, então o jogo pula este arquivo.","Le nom ne finit pas par .package, le jeu ignore donc ce fichier.","Der Name endet nicht auf .package, also überspringt das Spiel diese Datei.","Il nome non finisce in .package, quindi il gioco salta questo file."),
(147,"O caminho deste arquivo é muito longo e pode não carregar.","Le chemin de ce fichier est très long et risque de ne pas se charger.","Der Pfad dieser Datei ist sehr lang und lädt vielleicht nicht.","Il percorso di questo file è molto lungo e potrebbe non caricarsi."),
(148,"Este arquivo está cinco ou mais pastas para dentro e pode não ser lido.","Ce fichier se trouve à cinq dossiers de profondeur ou plus et risque de ne pas être lu.","Diese Datei liegt fünf oder mehr Ordner tief und wird vielleicht nicht gelesen.","Questo file si trova a cinque o più cartelle di profondità e potrebbe non essere letto."),
(149,"Ele compartilha um ID de objeto com outro arquivo. Só um deles pode aparecer no jogo.","Il partage un ID d'objet avec un autre fichier. Un seul des deux peut apparaître dans le jeu.","Sie teilt eine Objekt-ID mit einer anderen Datei. Nur eine davon kann im Spiel erscheinen.","Condivide un ID oggetto con un altro file. Solo uno dei due può comparire nel gioco."),
(150,"Outro arquivo tem o mesmo nome com conteúdo diferente. Talvez você esteja usando uma versão antiga.","Un autre fichier porte le même nom avec un contenu différent. Vous utilisez peut-être une ancienne version.","Eine andere Datei hat denselben Namen mit anderem Inhalt. Vielleicht nutzt du eine alte Version.","Un altro file ha lo stesso nome con contenuto diverso. Forse stai usando una versione vecchia."),
(151,"Existe uma cópia exata deste arquivo. Inofensiva, mas uma pode sair.","Il existe une copie exacte de ce fichier. Sans danger, mais l'une peut partir.","Es gibt eine exakte Kopie dieser Datei. Harmlos, aber eine kann weg.","Esiste una copia esatta di questo file. Innocua, ma una può andare via."),
(152,"Ele compartilha peças idênticas com outro arquivo. Inofensivo.","Il partage des éléments identiques avec un autre fichier. Sans danger.","Sie teilt identische Teile mit einer anderen Datei. Harmlos.","Condivide pezzi identici con un altro file. Innocuo."),
(153,"Outro arquivo muda o mesmo comportamento do jogo e carrega depois, então provavelmente vence. Este arquivo talvez não esteja fazendo nada.","Un autre fichier modifie le même comportement du jeu et est chargé après, il gagne donc probablement. Ce fichier ne sert peut-être à rien.","Eine andere Datei ändert dasselbe Spielverhalten und lädt später, gewinnt also wahrscheinlich. Diese Datei bewirkt vielleicht gar nichts.","Un altro file cambia lo stesso comportamento del gioco e carica dopo, quindi probabilmente vince. Questo file forse non sta facendo niente."),
(154,"Outro arquivo traz a mesma malha ou textura e carrega depois, então provavelmente vence. Este arquivo talvez não esteja fazendo nada.","Un autre fichier contient le même maillage ou la même texture et est chargé après, il gagne donc probablement. Ce fichier ne sert peut-être à rien.","Eine andere Datei enthält dasselbe Mesh oder dieselbe Textur und lädt später, gewinnt also wahrscheinlich. Diese Datei bewirkt vielleicht gar nichts.","Un altro file contiene la stessa mesh o texture e carica dopo, quindi probabilmente vince. Questo file forse non sta facendo niente."),
(155,"Este arquivo carrega por último e substitui parte de outro arquivo. Se o que você esperava vem do outro arquivo, este está bloqueando.","Ce fichier est chargé en dernier et remplace une partie d'un autre fichier. Si ce que vous attendiez vient de l'autre fichier, celui-ci le bloque.","Diese Datei lädt zuletzt und überschreibt einen Teil einer anderen Datei. Wenn das, was du erwartet hast, aus der anderen Datei kommt, blockiert diese es.","Questo file carica per ultimo e sostituisce parte di un altro file. Se quello che ti aspettavi viene dall'altro file, questo lo sta bloccando."),
(156,"Um substituto só funciona quando nada mais substitui a mesma coisa. Procure um segundo substituto com outro nome ou de outro criador.","Un remplacement ne fonctionne que si rien d'autre ne remplace la même chose. Cherchez un deuxième remplacement sous un autre nom ou d'un autre créateur.","Ein Ersatz funktioniert nur, wenn nichts anderes dasselbe ersetzt. Such nach einem zweiten Ersatz unter anderem Namen oder von einem anderen Ersteller.","Un sostituto funziona solo quando nient'altro sostituisce la stessa cosa. Cerca un secondo sostituto con un altro nome o di un altro creatore."),
(157,"Apague os arquivos de cache do jogo (Groups.cache e Accessory.cache na sua pasta de documentos do The Sims 2) e depois reinicie o jogo.","Supprimez les fichiers de cache du jeu (Groups.cache et Accessory.cache dans votre dossier de documents des Sims 2), puis relancez le jeu.","Lösche die Cache-Dateien des Spiels (Groups.cache und Accessory.cache in deinem Dokumente-Ordner von Die Sims 2) und starte das Spiel neu.","Cancella i file di cache del gioco (Groups.cache e Accessory.cache nella tua cartella documenti di The Sims 2), poi riavvia il gioco."),
(158,"Veja a página de download: pode precisar de uma expansão, ou substituir só uma versão do item.","Vérifiez la page de téléchargement : il faut peut-être une extension, ou il ne remplace qu'une version de l'objet.","Sieh dir die Download-Seite an: Vielleicht braucht es ein Erweiterungspack, oder es ersetzt nur eine Version des Objekts.","Controlla la pagina di download: potrebbe servire un'espansione, o sostituire solo una versione dell'oggetto."),
(159,"Confira se o conteúdo personalizado está ativado nas opções do jogo.","Vérifiez que le contenu personnalisé est activé dans les options du jeu.","Prüfe, ob eigene Inhalte in den Spieloptionen eingeschaltet sind.","Assicurati che i contenuti personalizzati siano attivi nelle opzioni del gioco."),
(160,"Itens piscando em azul ou invisíveis geralmente significam que falta uma malha ou textura. Baixe a malha de novo da página do criador. Uma verificação de peças faltando está planejada para uma versão futura do Grim Sweeper.","Des objets qui clignotent en bleu ou sont invisibles signifient généralement qu'il manque un maillage ou une texture. Téléchargez à nouveau le maillage depuis la page du créateur. Une vérification des éléments manquants est prévue dans une future version de Grim Sweeper.","Blau blinkende oder unsichtbare Objekte bedeuten meist, dass ein Mesh oder eine Textur fehlt. Lade das Mesh erneut von der Seite des Erstellers herunter. Eine Prüfung auf fehlende Teile ist für eine spätere Version von Grim Sweeper geplant.","Oggetti che lampeggiano in blu o invisibili di solito significano che manca una mesh o una texture. Scarica di nuovo la mesh dalla pagina del creatore. Un controllo dei pezzi mancanti è previsto per una versione futura di Grim Sweeper."),
(161,"Tire primeiro seus downloads mais novos. Se o travamento parar, devolva-os metade por vez até ele voltar.","Retirez d'abord vos téléchargements les plus récents. Si le plantage s'arrête, remettez-les par moitiés jusqu'à ce qu'il revienne.","Nimm zuerst deine neuesten Downloads heraus. Hören die Abstürze auf, leg sie halbweise zurück, bis sie wiederkommen.","Togli prima i tuoi download più recenti. Se il crash si ferma, rimettili a metà per volta finché non torna."),
(162,"Apague os arquivos de cache do jogo (Groups.cache e Accessory.cache) e depois reinicie.","Supprimez les fichiers de cache du jeu (Groups.cache et Accessory.cache), puis relancez.","Lösche die Cache-Dateien des Spiels (Groups.cache und Accessory.cache) und starte neu.","Cancella i file di cache del gioco (Groups.cache e Accessory.cache), poi riavvia."),
(163,"Itens que somem ou trocam de lugar geralmente compartilham um ID de objeto com outro download. Veja as seções \"Mesmo ID\".","Les objets qui disparaissent ou changent de place partagent généralement un ID d'objet avec un autre téléchargement. Voir les sections « Même ID ».","Objekte, die verschwinden oder die Plätze tauschen, teilen meist eine Objekt-ID mit einem anderen Download. Sieh dir die Abschnitte „Gleiche ID“ an.","Gli oggetti che spariscono o si scambiano di posto di solito condividono un ID oggetto con un altro download. Guarda le sezioni \"Stesso ID\"."),
(164,"Uma recolor só aparece quando a malha dela também está instalada.","Un recolor n'apparaît que si son maillage est aussi installé.","Ein Recolor erscheint nur, wenn sein Mesh auch installiert ist.","Un recolor compare solo se è installata anche la sua mesh."),
(165,"Dois mods que mudam o mesmo comportamento não podem funcionar juntos. Veja a seção \"Conflitos entre mods\".","Deux mods qui modifient le même comportement ne peuvent pas fonctionner ensemble. Voir la section « Conflits entre mods ».","Zwei Mods, die dasselbe Verhalten ändern, können nicht beide funktionieren. Sieh dir den Abschnitt „Mod-Konflikte“ an.","Due mod che cambiano lo stesso comportamento non possono funzionare entrambe. Guarda la sezione \"Conflitti tra mod\"."),
(166,"Confira se o mod combina com a sua versão do jogo e suas expansões.","Vérifiez que le mod correspond à votre version du jeu et à vos extensions.","Prüfe, ob der Mod zu deiner Spielversion und deinen Erweiterungspacks passt.","Controlla che la mod sia adatta alla tua versione del gioco e alle tue espansioni."),
(167,"Arquivos danificados e cópias exatas deixam o carregamento mais lento. Limpe primeiro as seções vermelhas e rosas.","Les fichiers endommagés et les copies exactes ralentissent le chargement. Videz d'abord les sections rouges et roses.","Beschädigte Dateien und exakte Kopien verlangsamen das Laden. Räum zuerst die roten und rosa Abschnitte auf.","I file danneggiati e le copie esatte rallentano il caricamento. Sistema prima le sezioni rosse e rosa."),
(168,"Tire metade dos seus downloads e teste. Repita com a metade que ainda tem o problema até achar o arquivo.","Retirez la moitié de vos téléchargements et testez. Recommencez avec la moitié qui a encore le problème jusqu'à trouver le fichier.","Nimm die Hälfte deiner Downloads heraus und teste. Wiederhole es mit der Hälfte, die das Problem noch hat, bis du die Datei findest.","Togli metà dei tuoi download e prova. Ripeti con la metà che ha ancora il problema finché non trovi il file."),
(169,"Eu jogo The Sims 2 no PC com conteúdo personalizado e mods. Verifiquei minha pasta Downloads com uma ferramenta chamada Grim Sweeper e preciso de ajuda para achar a causa de um problema.","Je joue aux Sims 2 sur PC avec du contenu personnalisé et des mods. J'ai analysé mon dossier Downloads avec un outil appelé Grim Sweeper, et j'ai besoin d'aide pour trouver la cause d'un problème.","Ich spiele Die Sims 2 am PC mit eigenen Inhalten und Mods. Ich habe meinen Downloads-Ordner mit einem Tool namens Grim Sweeper geprüft und brauche Hilfe, die Ursache eines Problems zu finden.","Gioco a The Sims 2 su PC con contenuti personalizzati e mod. Ho scansionato la mia cartella Downloads con uno strumento chiamato Grim Sweeper e ho bisogno di aiuto per trovare la causa di un problema."),
(170,"MEU PROBLEMA","MON PROBLÈME","MEIN PROBLEM","IL MIO PROBLEMA"),
(171,"DETALHES QUE SÓ EU SEI (preenchi antes de enviar)","DÉTAILS QUE JE SUIS SEUL À CONNAÎTRE (remplis avant d'envoyer)","DETAILS, DIE NUR ICH KENNE (vor dem Senden ausgefüllt)","DETTAGLI CHE SO SOLO IO (compilati prima di inviare)"),
(172,"- Edição do jogo (Ultimate Collection, Legacy Collection, discos ou Mac Super Collection):","- Édition du jeu (Ultimate Collection, Legacy Collection, disques ou Mac Super Collection) :","- Spielversion (Ultimate Collection, Legacy Collection, Discs oder Mac Super Collection):","- Edizione del gioco (Ultimate Collection, Legacy Collection, dischi o Mac Super Collection):"),
(173,"- Quando acontece (o que meu Sim está fazendo, qual NPC, veículo ou evento aparece):","- Quand ça arrive (ce que fait mon Sim, quel PNJ, véhicule ou événement apparaît) :","- Wann es passiert (was mein Sim gerade tut, welcher NPC, welches Fahrzeug oder Ereignis auftaucht):","- Quando succede (cosa sta facendo il mio Sim, quale PNG, veicolo o evento compare):"),
(174,"- O que eu instalei para isso (nome do arquivo, criador e link de download se eu tiver):","- Ce que j'ai installé pour ça (nom du fichier, créateur et lien de téléchargement si je l'ai) :","- Was ich dafür installiert habe (Dateiname, Ersteller und Download-Link, falls vorhanden):","- Cosa ho installato per questo (nome del file, creatore e link di download se ce l'ho):"),
(175,"- O que eu já tentei:","- Ce que j'ai déjà essayé :","- Was ich schon versucht habe:","- Cosa ho già provato:"),
(176,"- Fechei completamente e reiniciei o jogo depois de instalar (sim / não):","- Ai-je complètement fermé et relancé le jeu après l'installation (oui / non) :","- Habe ich das Spiel nach der Installation ganz geschlossen und neu gestartet (ja / nein):","- Ho chiuso del tutto e riavviato il gioco dopo l'installazione (sì / no):"),
(177,"- O problema já estava acontecendo quando salvei pela última vez (por exemplo, um carro ou NPC já a caminho ou estacionado):","- Le problème était-il déjà en cours à ma dernière sauvegarde (par exemple une voiture ou un PNJ déjà en route ou garé) :","- War das Problem beim letzten Speichern schon im Gang (zum Beispiel ein Auto oder NPC schon unterwegs oder geparkt):","- Il problema stava già succedendo quando ho salvato l'ultima volta (per esempio un'auto o un PNG già in arrivo o parcheggiato):"),
(178,"- Posso mandar uma captura de tela do problema: sim / não","- Je peux envoyer une capture d'écran du problème : oui / non","- Ich kann einen Screenshot des Problems schicken: ja / nein","- Posso mandare uno screenshot del problema: sì / no"),
(179,"O QUE A VERIFICAÇÃO ENCONTROU NOS ARQUIVOS QUE CORRESPONDEM À MINHA DESCRIÇÃO","CE QUE L'ANALYSE A TROUVÉ POUR LES FICHIERS QUI CORRESPONDENT À MA DESCRIPTION","WAS DIE PRÜFUNG BEI DEN DATEIEN GEFUNDEN HAT, DIE ZU MEINER BESCHREIBUNG PASSEN","COSA HA TROVATO LA SCANSIONE NEI FILE CHE CORRISPONDONO ALLA MIA DESCRIZIONE"),
(180,"A verificação não encontrou problemas nos arquivos correspondentes.","L'analyse n'a trouvé aucun problème dans les fichiers correspondants.","Die Prüfung hat bei den passenden Dateien keine Probleme gefunden.","La scansione non ha trovato problemi nei file corrispondenti."),
(181,"A ferramenta não conseguiu identificar o nome de um item ou criador na minha descrição, então não encontrou arquivos.","L'outil n'a pas pu repérer un nom d'objet ou de créateur dans ma description, il n'a donc trouvé aucun fichier.","Das Tool konnte keinen Objekt- oder Erstellernamen in meiner Beschreibung erkennen und hat daher keine Dateien gefunden.","Lo strumento non è riuscito a riconoscere il nome di un oggetto o di un creatore nella mia descrizione, quindi non ha trovato file."),
(182,"ARQUIVOS QUE CORRESPONDEM À MINHA DESCRIÇÃO (os caminhos são dentro da minha pasta Downloads, com o tamanho do arquivo, quantos itens tem dentro, para qual jogo é, os objetos dentro com seus IDs e o modelo que cada objeto usa)","FICHIERS QUI CORRESPONDENT À MA DESCRIPTION (les chemins sont à l'intérieur de mon dossier Downloads, avec la taille du fichier, le nombre d'éléments, le jeu concerné, les objets à l'intérieur avec leurs ID et le modèle utilisé par chaque objet)","DATEIEN, DIE ZU MEINER BESCHREIBUNG PASSEN (Pfade innerhalb meines Downloads-Ordners, mit Dateigröße, Anzahl der Einträge, für welches Spiel die Datei ist, den Objekten darin mit ihren IDs und dem Modell jedes Objekts)","FILE CHE CORRISPONDONO ALLA MIA DESCRIZIONE (i percorsi sono dentro la mia cartella Downloads, con dimensione del file, numero di elementi, per quale gioco è, gli oggetti dentro con i loro ID e il modello usato da ogni oggetto)"),
(183,"feito para outro jogo, não para o The Sims 2","fait pour un autre jeu, pas pour Les Sims 2","für ein anderes Spiel, nicht für Die Sims 2","fatto per un altro gioco, non per The Sims 2"),
(184,"não é um arquivo package legível","pas un fichier package lisible","keine lesbare Package-Datei","non è un file package leggibile"),
(185,"não é um arquivo .package, o jogo o ignora","pas un fichier .package, le jeu l'ignore","keine .package-Datei, das Spiel überspringt sie","non è un file .package, il gioco lo salta"),
(186,"package do The Sims 2, mas vazio","package des Sims 2, mais vide","Package für Die Sims 2, aber leer","package di The Sims 2, ma vuoto"),
(187,"package do The Sims 2","package des Sims 2","Package für Die Sims 2","package di The Sims 2"),
(188,"MINHA PASTA DOWNLOADS EM RESUMO","MON DOSSIER DOWNLOADS EN BREF","MEIN DOWNLOADS-ORDNER AUF EINEN BLICK","LA MIA CARTELLA DOWNLOADS IN BREVE"),
(189,"O QUE A VERIFICAÇÃO NÃO CONSEGUE VER","CE QUE L'ANALYSE NE PEUT PAS VOIR","WAS DIE PRÜFUNG NICHT SEHEN KANN","COSA LA SCANSIONE NON PUÒ VEDERE"),
(190,"Malhas ou texturas faltando, quais expansões eu tenho, a versão do meu jogo, os arquivos do próprio jogo e qualquer coisa fora da pasta Downloads. Ela também não sabe qual objeto do jogo eu estou vendo. \"Carrega por último\" nos resultados é o melhor palpite da ferramenta pela ordem alfabética.","Les maillages ou textures manquants, les extensions que j'ai, ma version du jeu, les fichiers du jeu lui-même et tout ce qui est hors du dossier Downloads. Elle ne peut pas non plus savoir quel objet du jeu je regarde. « Chargé en dernier » dans les constats est la meilleure supposition de l'outil d'après l'ordre alphabétique.","Fehlende Meshes oder Texturen, welche Erweiterungspacks ich habe, meine Spielversion, die eigenen Dateien des Spiels und alles außerhalb des Downloads-Ordners. Sie kann auch nicht erkennen, welches Objekt im Spiel ich mir ansehe. „Lädt zuletzt“ in den Befunden ist die beste Schätzung des Tools nach alphabetischer Reihenfolge.","Mesh o texture mancanti, quali espansioni ho, la mia versione del gioco, i file del gioco stesso e qualsiasi cosa fuori dalla cartella Downloads. Non può nemmeno sapere quale oggetto del gioco sto guardando. \"Carica per ultimo\" nei risultati è la migliore ipotesi dello strumento in base all'ordine alfabetico."),
(191,"CAUSAS COMUNS QUE VALE A PENA CONFERIR","CAUSES FRÉQUENTES À VÉRIFIER","HÄUFIGE URSACHEN, DIE MAN PRÜFEN SOLLTE","CAUSE COMUNI DA CONTROLLARE"),
(192,"- Um download feito para outro jogo. The Sims 3 e The Sims 4 também usam arquivos .package, e alguns criadores fazem o mesmo item para vários jogos.","- Un téléchargement fait pour un autre jeu. Les Sims 3 et Les Sims 4 utilisent aussi des fichiers .package, et certains créateurs font le même objet pour plusieurs jeux.","- Ein Download für ein anderes Spiel. Die Sims 3 und Die Sims 4 nutzen auch .package-Dateien, und manche Ersteller machen dasselbe Objekt für mehrere Spiele.","- Un download fatto per un altro gioco. Anche The Sims 3 e The Sims 4 usano file .package, e alcuni creatori fanno lo stesso oggetto per più giochi."),
(193,"- Um arquivo pequeno demais para o que deveria ter. Objetos e substitutos costumam ter dezenas de KB ou mais, então um arquivo de algumas centenas de bytes provavelmente está vazio ou é um download que falhou.","- Un fichier bien trop petit pour ce qu'il devrait contenir. Les objets et remplacements font en général des dizaines de Ko ou plus, donc un fichier de quelques centaines d'octets est probablement vide ou un téléchargement raté.","- Eine Datei, die viel zu klein für ihren Inhalt ist. Objekte und Ersatzdateien haben meist Dutzende KB oder mehr, also ist eine Datei von ein paar hundert Bytes wahrscheinlich leer oder ein fehlgeschlagener Download.","- Un file troppo piccolo per quello che dovrebbe contenere. Oggetti e sostituti di solito pesano decine di KB o più, quindi un file di poche centinaia di byte probabilmente è vuoto o è un download non riuscito."),
(194,"- Um substituto feito para um objeto diferente do que eu vejo. O jogo muitas vezes tem vários objetos que compartilham a mesma aparência. Por exemplo, a carona da carreira policial, a polícia que atende chamados e o agente de controle de animais do Bichos de Estimação dirigem o mesmo carro de polícia, e um substituto default só muda aquele para o qual foi feito.","- Un remplacement fait pour un autre objet que celui que je vois. Le jeu a souvent plusieurs objets qui partagent la même apparence. Par exemple, la voiture de covoiturage de la carrière Police, la police qui répond aux appels et l'agent de contrôle des animaux d'Animaux & Cie conduisent la même voiture de police, et un remplacement par défaut ne change que celui pour lequel il a été fait.","- Ein Ersatz für ein anderes Objekt als das, das ich sehe. Das Spiel hat oft mehrere Objekte mit demselben Aussehen. Zum Beispiel fahren die Fahrgemeinschaft der Polizeikarriere, die Polizei, die auf Notrufe reagiert, und der Tierfänger aus Haustiere alle dasselbe Polizeiauto, und ein Default-Ersatz ändert nur das, wofür er gemacht wurde.","- Un sostituto fatto per un oggetto diverso da quello che vedo. Il gioco spesso ha più oggetti che condividono lo stesso aspetto. Per esempio, l'auto di servizio della carriera di polizia, la polizia che risponde alle chiamate e l'accalappiacani di Animali a Pelo-sì guidano tutti la stessa auto della polizia, e un sostituto default cambia solo quello per cui è stato fatto."),
(195,"- Outro arquivo que substitui a mesma coisa e carrega depois. Arquivos que compartilham um ID de objeto substituem uns aos outros.","- Un autre fichier qui remplace la même chose et est chargé après. Les fichiers qui partagent un ID d'objet se remplacent entre eux.","- Eine andere Datei, die dasselbe ersetzt und später lädt. Dateien mit derselben Objekt-ID ersetzen sich gegenseitig.","- Un altro file che sostituisce la stessa cosa e carica dopo. I file che condividono un ID oggetto si sostituiscono a vicenda."),
(196,"- Uma mudança feita com o jogo aberto, ou um NPC ou carro que já estava a caminho quando o jogo foi salvo. O jogo precisa ser reiniciado por completo para pegar downloads novos.","- Un changement fait pendant que le jeu tournait, ou un PNJ ou une voiture déjà en route au moment de la sauvegarde. Le jeu doit être complètement relancé pour prendre en compte les nouveaux téléchargements.","- Eine Änderung bei laufendem Spiel oder ein NPC oder Auto, das beim Speichern schon unterwegs war. Das Spiel muss ganz neu gestartet werden, um neue Downloads zu übernehmen.","- Una modifica fatta mentre il gioco era aperto, o un PNG o un'auto già in arrivo quando il gioco è stato salvato. Il gioco va riavviato del tutto per prendere i nuovi download."),
(197,"COMO EU GOSTARIA QUE VOCÊ AJUDASSE","COMMENT J'AIMERAIS QUE VOUS M'AIDIEZ","WIE DU MIR HELFEN KANNST","COME VORREI CHE MI AIUTASSI"),
(198,"1. Liste as causas mais prováveis, da mais provável para a menos, e diga por quê.","1. Listez les causes les plus probables, la plus probable en premier, et expliquez pourquoi.","1. Nenne die wahrscheinlichsten Ursachen, die wahrscheinlichste zuerst, und erklär warum.","1. Elenca le cause più probabili, la più probabile per prima, e spiega perché."),
(199,"2. Me dê verificações passo a passo que eu possa fazer, em linguagem simples.","2. Donnez-moi des vérifications étape par étape que je peux faire, en langage simple.","2. Gib mir Schritt-für-Schritt-Prüfungen, die ich machen kann, in einfacher Sprache.","2. Dammi controlli passo passo che posso fare, con parole semplici."),
(200,"3. Se faltar algum detalhe acima ou você precisar de mais informação, me faça primeiro até três perguntas curtas.","3. S'il manque des détails ci-dessus ou s'il vous faut plus d'informations, posez-moi d'abord jusqu'à trois questions courtes.","3. Wenn oben Details fehlen oder du mehr Infos brauchst, stell mir zuerst bis zu drei kurze Fragen.","3. Se manca qualche dettaglio qui sopra o ti servono più informazioni, fammi prima fino a tre domande brevi."),
(201,"4. Se uma captura de tela ajudar, peça uma.","4. Si une capture d'écran peut aider, demandez-m'en une.","4. Wenn ein Screenshot hilft, frag mich danach.","4. Se uno screenshot può aiutare, chiedimelo."),
(202,"5. Não me diga para apagar arquivos. Sugira tirar um arquivo do Downloads para testar, assim eu posso devolvê-lo.","5. Ne me dites pas de supprimer des fichiers. Proposez de sortir un fichier de Downloads pour tester, pour que je puisse le remettre.","5. Sag mir nicht, dass ich Dateien löschen soll. Schlag vor, eine Datei zum Testen aus Downloads herauszunehmen, damit ich sie zurücklegen kann.","5. Non dirmi di cancellare file. Suggerisci di togliere un file da Downloads per provare, così posso rimetterlo."),
]
~~~~

## i18n/tr/c5.py

SHA-256: `5c1a7061901490845527f1697a1fa141ee49a6185e97b772a59c1ac432ecb5ce`

~~~~python
C=[
(203,"Os mods que você retira para teste vão para:","Les mods retirés pour test vont dans :","Zum Testen herausgenommene Mods landen in:","Le mod che togli per i test finiscono in:"),
(204,"Procurar...","Parcourir...","Durchsuchen...","Sfoglia..."),
(205,"Usar a pasta padrão","Utiliser le dossier par défaut","Standardordner verwenden","Usa la cartella predefinita"),
(206,"Colar um caminho","Coller un chemin","Pfad einfügen","Incolla un percorso"),
(207,"Verificar de novo","Analyser à nouveau","Erneut prüfen","Scansiona di nuovo"),
(208,"Verificando...","Analyse en cours...","Prüfe...","Scansione in corso..."),
(209,"Cole o caminho de uma pasta, por exemplo D:\\Coisas Sims","Collez le chemin d'un dossier, par exemple D:\\Trucs Sims","Füge einen Ordnerpfad ein, zum Beispiel D:\\Sims Zeug","Incolla il percorso di una cartella, per esempio D:\\Roba Sims"),
(210,"Usar esta pasta","Utiliser ce dossier","Diesen Ordner verwenden","Usa questa cartella"),
(211,"Esperando na sua pasta de teste:","En attente dans votre dossier de test :","Wartet in deinem Testordner:","In attesa nella tua cartella di test:"),
(212,"Estes arquivos estão fora do jogo por enquanto. Devolva um para levá-lo de volta à pasta original no Downloads.","Ces fichiers sont hors du jeu pour l'instant. Remettez-en un pour le renvoyer dans son dossier d'origine dans Downloads.","Diese Dateien sind vorerst aus dem Spiel. Leg eine zurück, um sie in ihren ursprünglichen Ordner in Downloads zu bringen.","Questi file sono fuori dal gioco per ora. Rimettine uno per riportarlo nella sua cartella originale in Downloads."),
(213,"Os botões \"Retirar para teste\" aparecem quando você abre o relatório executando o Grim Sweeper, e funcionam enquanto a janela dele estiver aberta.","Les boutons « Retirer pour test » apparaissent quand vous ouvrez le rapport en lançant Grim Sweeper, et fonctionnent tant que sa fenêtre reste ouverte.","Die Knöpfe „Zum Testen herausnehmen“ erscheinen, wenn du den Bericht über Grim Sweeper öffnest, und funktionieren, solange sein Fenster offen bleibt.","I pulsanti \"Togli per i test\" compaiono quando apri il rapporto avviando Grim Sweeper, e funzionano finché la sua finestra resta aperta."),
(214,"O Grim Sweeper está fechado. Abra de novo para mover arquivos.","Grim Sweeper est fermé. Relancez-le pour déplacer des fichiers.","Grim Sweeper ist geschlossen. Starte es erneut, um Dateien zu verschieben.","Grim Sweeper è chiuso. Riaprilo per spostare i file."),
(215,"Retirar para teste","Retirer pour test","Zum Testen herausnehmen","Togli per i test"),
(216,"Devolver ao Downloads","Remettre dans Downloads","Zurück in Downloads","Rimetti in Downloads"),
(217,"Fora para teste","Retiré pour test","Zum Testen draußen","Fuori per i test"),
(218,"Algo deu errado.","Une erreur s'est produite.","Etwas ist schiefgelaufen.","Qualcosa è andato storto."),
(219,"De volta à pasta padrão.","Retour au dossier par défaut.","Zurück zum Standardordner.","Di nuovo la cartella predefinita."),
(220,"Uma janela de pasta está abrindo. Ela pode aparecer atrás desta janela do navegador.","Une fenêtre de choix de dossier s'ouvre. Elle peut apparaître derrière cette fenêtre du navigateur.","Ein Ordnerfenster öffnet sich. Es erscheint vielleicht hinter diesem Browserfenster.","Si sta aprendo una finestra per scegliere la cartella. Potrebbe comparire dietro questa finestra del browser."),
(221,"Nenhuma pasta escolhida, nada mudou.","Aucun dossier choisi, rien n'a changé.","Kein Ordner gewählt, nichts geändert.","Nessuna cartella scelta, non è cambiato niente."),
(222,"Primeiro cole o caminho de uma pasta.","Collez d'abord le chemin d'un dossier.","Füge zuerst einen Ordnerpfad ein.","Prima incolla il percorso di una cartella."),
(223,"Não sobrou nada para retirar aqui.","Plus rien à retirer ici.","Hier gibt es nichts mehr herauszunehmen.","Qui non c'è più niente da togliere."),
(224,"Nada daqui está fora para teste.","Rien ici n'est retiré pour test.","Nichts hier ist zum Testen draußen.","Niente qui è fuori per i test."),
(225,"Retirar tudo desta seção","Tout retirer dans cette section","Alles in diesem Abschnitt herausnehmen","Togli tutto in questa sezione"),
(226,"Retirar tudo deste grupo","Tout retirer dans ce groupe","Alles in dieser Gruppe herausnehmen","Togli tutto in questo gruppo"),
(227,"Devolver tudo","Tout remettre","Alles zurücklegen","Rimetti tutto"),
(228,"Manter um de cada, retirar o resto","Garder un de chaque, retirer le reste","Eins von jedem behalten, den Rest herausnehmen","Tieni uno per tipo, togli il resto"),
(229,"Manter o último, retirar o resto","Garder le dernier, retirer le reste","Den letzten behalten, den Rest herausnehmen","Tieni l'ultimo, togli il resto"),
(230,"Nada a fazer: cada grupo aqui já tem só uma cópia no Downloads.","Rien à faire : chaque groupe ici n'a déjà plus qu'une copie dans Downloads.","Nichts zu tun: Jede Gruppe hier hat schon nur eine Kopie in Downloads.","Niente da fare: ogni gruppo qui ha già una sola copia in Downloads."),
(231,"Nada a fazer: cada ID aqui já tem só um arquivo no Downloads.","Rien à faire : chaque ID ici n'a déjà plus qu'un fichier dans Downloads.","Nichts zu tun: Jede ID hier hat schon nur eine Datei in Downloads.","Niente da fare: ogni ID qui ha già un solo file in Downloads."),
(232,"última pasta","dernier dossier","letzter Ordner","ultima cartella"),
(233,"Retirar","Retirer","Herausnehmen","Togli"),
(234,"Devolver","Remettre","Zurücklegen","Rimetti"),
(235,"Retirado","Retiré","Herausgenommen","Tolto"),
(236,"Tudo retirado","Tout est retiré","Alle herausgenommen","Tutto tolto"),
(237,"Descompactado","Décompressé","Entpackt","Estratto"),
(238,"Descompactando...","Décompression...","Entpacke...","Estrazione..."),
(239,"Descompactar aqui","Décompresser ici","Hier entpacken","Estrai qui"),
(240,"Tudo descompactado","Tout est décompressé","Alle entpackt","Tutto estratto"),
(241,"Pronto. Clique em \"Verificar de novo\" para conferir os arquivos novos.","C'est fait. Cliquez sur « Analyser à nouveau » pour vérifier les nouveaux fichiers.","Fertig. Klicke auf „Erneut prüfen“, um die neuen Dateien zu prüfen.","Fatto. Premi \"Scansiona di nuovo\" per controllare i nuovi file."),
(242,"Instalar com o Clean Installer","Installer avec Clean Installer","Mit Clean Installer installieren","Installa con Clean Installer"),
(243,"Guardado","Rangé","Weggeräumt","Messo via"),
(244,"Instalado","Installé","Installiert","Installato"),
(245,"Esperando a janela do Clean Installer...","En attente de la fenêtre du Clean Installer...","Warte auf das Fenster des Clean Installers...","In attesa della finestra del Clean Installer..."),
(246,"Se o Windows pedir permissão para abrir o Clean Installer, escolha Sim.","Si Windows demande l'autorisation d'ouvrir le Clean Installer, choisissez Oui.","Wenn Windows um Erlaubnis bittet, den Clean Installer zu öffnen, wähle Ja.","Se Windows chiede il permesso di aprire il Clean Installer, scegli Sì."),
(247,"O Clean Installer fechou na hora e nada novo apareceu.","Le Clean Installer s'est fermé tout de suite et rien de nouveau n'est apparu.","Der Clean Installer hat sich sofort geschlossen, und nichts Neues ist aufgetaucht.","Il Clean Installer si è chiuso subito e non è comparso niente di nuovo."),
(248,"Nada novo apareceu em Downloads, Teleport, LotCatalog ou SavedSims, então o pack fica aqui.","Rien de nouveau n'est apparu dans Downloads, Teleport, LotCatalog ou SavedSims, le pack reste donc ici.","Nichts Neues ist in Downloads, Teleport, LotCatalog oder SavedSims aufgetaucht, also bleibt das Pack hier.","Non è comparso niente di nuovo in Downloads, Teleport, LotCatalog o SavedSims, quindi il pack resta qui."),
(249,"Se você instalou mesmo assim, use \"Guardar o pack\".","Si vous l'avez bien installé, utilisez « Ranger le pack ».","Wenn du es doch installiert hast, nutze „Pack wegräumen“.","Se l'hai installato comunque, usa \"Metti via il pack\"."),
(250,"Guardar o pack","Ranger le pack","Pack wegräumen","Metti via il pack"),
(251,"Sims2Pack Clean Installer:","Sims2Pack Clean Installer :","Sims2Pack Clean Installer:","Sims2Pack Clean Installer:"),
(252,"Não encontrado","Introuvable","Nicht gefunden","Non trovato"),
(253,"Mudar pasta","Changer de dossier","Ordner ändern","Cambia cartella"),
(254,"Cole a pasta do Clean Installer, por exemplo D:\\Sims 2 Clean Installer","Collez le dossier du Clean Installer, par exemple D:\\Sims 2 Clean Installer","Füge den Ordner des Clean Installers ein, zum Beispiel D:\\Sims 2 Clean Installer","Incolla la cartella del Clean Installer, per esempio D:\\Sims 2 Clean Installer"),
(255,"servidor errado","mauvais hôte","falscher Host","host sbagliato"),
(256,"este relatório está desatualizado, feche-o e abra o Grim Sweeper de novo","ce rapport n'est plus à jour, fermez-le et relancez Grim Sweeper","dieser Bericht ist veraltet, schließ ihn und starte Grim Sweeper erneut","questo rapporto non è aggiornato, chiudilo e riavvia Grim Sweeper"),
(257,"método errado","mauvaise méthode","falsche Methode","metodo sbagliato"),
(258,"pedido inválido","requête invalide","ungültige Anfrage","richiesta non valida"),
(259,"caminho vazio","chemin vide","leerer Pfad","percorso vuoto"),
(260,"não é um caminho relativo","pas un chemin relatif","kein relativer Pfad","non è un percorso relativo"),
(261,"não é um caminho dentro da pasta","pas un chemin à l'intérieur du dossier","kein Pfad innerhalb des Ordners","non è un percorso dentro la cartella"),
(262,"só arquivos .package podem ser movidos","seuls les fichiers .package peuvent être déplacés","nur .package-Dateien können verschoben werden","si possono spostare solo file .package"),
(263,"o arquivo não está mais lá","le fichier n'est plus là","die Datei ist nicht mehr da","il file non c'è più"),
(264,"isso não é um arquivo normal","ce n'est pas un fichier normal","das ist keine normale Datei","questo non è un file normale"),
(265,"já existe um arquivo com este nome na outra pasta, nada foi movido","un fichier de ce nom existe déjà dans l'autre dossier, rien n'a été déplacé","eine Datei mit diesem Namen liegt schon im anderen Ordner, nichts wurde verschoben","c'è già un file con questo nome nell'altra cartella, non è stato spostato niente"),
(266,"já existe um arquivo com este nome em Grimsweeper_empty, nada foi movido","un fichier de ce nom existe déjà dans Grimsweeper_empty, rien n'a été déplacé","eine Datei mit diesem Namen liegt schon in Grimsweeper_empty, nichts wurde verschoben","c'è già un file con questo nome in Grimsweeper_empty, non è stato spostato niente"),
(267,"já existe um arquivo com este nome no Downloads, nada foi movido","un fichier de ce nom existe déjà dans Downloads, rien n'a été déplacé","eine Datei mit diesem Namen liegt schon in Downloads, nichts wurde verschoben","c'è già un file con questo nome in Downloads, non è stato spostato niente"),
(268,"a cópia não ficou igual ao original","la copie ne correspondait pas à l'original","die Kopie stimmte nicht mit dem Original überein","la copia non corrispondeva all'originale"),
(269,"nenhuma pasta escolhida","aucun dossier choisi","kein Ordner gewählt","nessuna cartella scelta"),
(270,"isso não é o caminho completo de uma pasta","ce n'est pas le chemin complet d'un dossier","das ist kein vollständiger Ordnerpfad","questo non è il percorso completo di una cartella"),
(271,"essa pasta não existe","ce dossier n'existe pas","dieser Ordner existiert nicht","questa cartella non esiste"),
(272,"essa pasta está dentro do Downloads, então o jogo continuaria carregando os mods. Escolha uma pasta fora do Downloads","ce dossier est dans Downloads, le jeu chargerait donc encore les mods. Choisissez un dossier hors de Downloads","dieser Ordner liegt in Downloads, also würde das Spiel die Mods weiter laden. Wähle einen Ordner außerhalb von Downloads","questa cartella è dentro Downloads, quindi il gioco caricherebbe ancora le mod. Scegli una cartella fuori da Downloads"),
(273,"essa pasta contém sua pasta Downloads. Escolha outra","ce dossier contient votre dossier Downloads. Choisissez-en un autre","dieser Ordner enthält deinen Downloads-Ordner. Wähle einen anderen","questa cartella contiene la tua cartella Downloads. Scegline un'altra"),
(274,"Não consegui abrir a janela de pasta aqui. Cole o caminho da pasta abaixo.","Je n'ai pas pu ouvrir la fenêtre de dossier ici. Collez le chemin du dossier ci-dessous.","Ich konnte das Ordnerfenster hier nicht öffnen. Füge den Ordnerpfad unten ein.","Non sono riuscito ad aprire la finestra delle cartelle qui. Incolla qui sotto il percorso della cartella."),
(275,"o arquivo compactado não está mais lá","l'archive n'est plus là","das Archiv ist nicht mehr da","l'archivio non c'è più"),
(276,"aqui só dá para descompactar arquivos .zip, .rar e .7z","seuls les fichiers .zip, .rar et .7z peuvent être décompressés ici","hier lassen sich nur .zip-, .rar- und .7z-Dateien entpacken","qui si possono estrarre solo file .zip, .rar e .7z"),
(277,"o arquivo compactado está vazio, então nada foi descompactado e ele fica onde está","l'archive est vide, rien n'a donc été décompressé et elle reste à sa place","das Archiv ist leer, also wurde nichts entpackt und es bleibt, wo es ist","l'archivio è vuoto, quindi non è stato estratto niente e resta dov'è"),
(278,"o arquivo compactado é grande demais","l'archive est trop volumineuse","das Archiv ist zu groß","l'archivio è troppo grande"),
(279,"aqui só dá para instalar arquivos .Sims2Pack","seuls les fichiers .Sims2Pack peuvent être installés ici","hier lassen sich nur .Sims2Pack-Dateien installieren","qui si possono installare solo file .Sims2Pack"),
(280,"o Sims2Pack Clean Installer só funciona no Windows","le Sims2Pack Clean Installer ne fonctionne que sous Windows","der Sims2Pack Clean Installer läuft nur unter Windows","il Sims2Pack Clean Installer funziona solo su Windows"),
(281,"Não encontrei o Sims2Pack Clean Installer. Indique a pasta dele em \"Ainda não instalados\"","Je n'ai pas trouvé le Sims2Pack Clean Installer. Indiquez son dossier dans « Pas encore installés »","Ich habe den Sims2Pack Clean Installer nicht gefunden. Gib seinen Ordner unter „Noch nicht installiert“ an","Non ho trovato il Sims2Pack Clean Installer. Indica la sua cartella in \"Non ancora installati\""),
(282,"O Windows pediu permissão para abrir o Clean Installer e a resposta foi Não, então nada foi instalado","Windows a demandé l'autorisation d'ouvrir le Clean Installer et la réponse a été Non, rien n'a donc été installé","Windows hat um Erlaubnis gebeten, den Clean Installer zu öffnen, und die Antwort war Nein, also wurde nichts installiert","Windows ha chiesto il permesso di aprire il Clean Installer e la risposta è stata No, quindi non è stato installato niente"),
(283,"o Clean Installer precisa de permissão de administrador e não consegui abri-lo assim. Tente executar o próprio Grim Sweeper como administrador (clique direito, Executar como administrador)","le Clean Installer a besoin des droits d'administrateur et je n'ai pas pu l'ouvrir ainsi. Essayez de lancer Grim Sweeper lui-même en tant qu'administrateur (clic droit, Exécuter en tant qu'administrateur)","der Clean Installer braucht Administratorrechte, und ich konnte ihn so nicht öffnen. Versuch, Grim Sweeper selbst als Administrator zu starten (Rechtsklick, Als Administrator ausführen)","il Clean Installer ha bisogno dei permessi di amministratore e non sono riuscito ad aprirlo così. Prova ad avviare Grim Sweeper stesso come amministratore (clic destro, Esegui come amministratore)"),
(284,"o pack não está mais lá","le pack n'est plus là","das Pack ist nicht mehr da","il pack non c'è più"),
(285,"o Clean Installer ficou aberto por mais de 30 minutos, então parei de esperar. Nada foi movido","le Clean Installer est resté ouvert plus de 30 minutes, j'ai donc arrêté d'attendre. Rien n'a été déplacé","der Clean Installer war länger als 30 Minuten offen, also habe ich aufgehört zu warten. Nichts wurde verschoben","il Clean Installer è rimasto aperto per più di 30 minuti, quindi ho smesso di aspettare. Non è stato spostato niente"),
(286,"já tem uma janela do Clean Installer aberta. Termine com ela primeiro","une fenêtre du Clean Installer est déjà ouverte. Terminez d'abord avec celle-là","ein Fenster des Clean Installers ist schon offen. Mach zuerst damit fertig","c'è già una finestra del Clean Installer aperta. Finisci prima con quella"),
(287,"não é um arquivo package (falta a assinatura DBPF)","pas un fichier package (signature DBPF manquante)","keine Package-Datei (DBPF-Signatur fehlt)","non è un file package (manca la firma DBPF)"),
(288,"o arquivo está incompleto (o índice aponta para além do fim do arquivo)","le fichier est incomplet (l'index pointe au-delà de la fin du fichier)","die Datei ist unvollständig (der Index zeigt über das Dateiende hinaus)","il file è incompleto (l'indice punta oltre la fine del file)"),
(289,"o arquivo está vazio (0 bytes)","le fichier est vide (0 octet)","die Datei ist leer (0 Bytes)","il file è vuoto (0 byte)"),
]
~~~~
