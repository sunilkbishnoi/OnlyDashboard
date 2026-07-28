<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Internal Network Assessment — Findings Dashboard</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.0/chart.umd.min.js"></script>
<style>
  :root{
    --bg:#03060a; --panel:#09131d; --panel-2:#0d1b27; --line:#203645; --text:#eef7ff; --sub:#8fa8bf; --mono:#c8d8e8;
    --crit:#ff647c; --high:#ff9d5c; --med:#f4c966; --low:#4ee59a; --accent:#48d6ff; --accent-2:#7be7ff;
    --shadow:0 18px 45px rgba(0,0,0,.45);
  }
  *{box-sizing:border-box}
  body{margin:0;min-height:100vh;background:
    radial-gradient(circle at top left, rgba(72,214,255,.18), transparent 28%),
    radial-gradient(circle at 85% 5%, rgba(255,157,92,.09), transparent 24%),
    linear-gradient(135deg,#03060a 0%,#07111b 100%);color:var(--text);font-family:Inter,-apple-system,'Segoe UI',sans-serif;-webkit-font-smoothing:antialiased}
  body::before{content:"";position:fixed;inset:0;pointer-events:none;background:
    linear-gradient(rgba(72,214,255,.04) 1px, transparent 1px),
    linear-gradient(90deg, rgba(72,214,255,.04) 1px, transparent 1px);background-size:34px 34px;opacity:.26;mask-image:linear-gradient(to bottom, rgba(0,0,0,.6), transparent 95%)}
  .mono{font-family:'IBM Plex Mono',monospace}
  .wrap{max-width:1220px;margin:0 auto;padding:36px 24px 80px;position:relative}
  header{display:flex;justify-content:space-between;align-items:flex-end;border:1px solid rgba(72,214,255,.16);background:linear-gradient(180deg, rgba(10,20,31,.95), rgba(7,14,24,.9));border-radius:20px;padding:22px 24px;box-shadow:var(--shadow);margin-bottom:20px}
  .eyebrow{font-size:11px;letter-spacing:.22em;color:var(--accent);text-transform:uppercase;font-family:'IBM Plex Mono',monospace;margin-bottom:8px}
  h1{margin:0;font-size:28px;font-weight:800;letter-spacing:-.01em;text-shadow:0 0 20px rgba(72,214,255,.2)}
  .sub{color:var(--sub);font-size:13px;margin-top:8px;line-height:1.55}
  .upload label{font-family:'IBM Plex Mono',monospace;font-size:12px;color:var(--text);border:1px solid rgba(72,214,255,.28);padding:9px 14px;border-radius:999px;cursor:pointer;background:linear-gradient(180deg, rgba(72,214,255,.12), rgba(72,214,255,.05));box-shadow:inset 0 0 0 1px rgba(255,255,255,.03);transition:.2s}
  .upload label:hover{border-color:var(--accent-2);color:var(--accent-2);box-shadow:0 0 0 1px rgba(72,214,255,.12) inset}
  .upload input{display:none}
  .badge{font-family:'IBM Plex Mono',monospace;font-size:11px;padding:4px 9px;border-radius:999px;border:1px solid rgba(255,255,255,.08);color:var(--accent-2);background:rgba(72,214,255,.08)}
  .panel{background:linear-gradient(180deg, rgba(12,22,34,.96), rgba(8,15,24,.95));border:1px solid rgba(72,214,255,.15);border-radius:16px;padding:18px 20px;margin-bottom:16px;box-shadow:var(--shadow);position:relative;overflow:hidden}
  .panel::before{content:"";position:absolute;inset:0 0 auto 0;height:2px;background:linear-gradient(90deg, transparent, var(--accent), transparent);opacity:.55}
  .panel h2{margin:0 0 5px;font-size:15px;font-weight:700;letter-spacing:.01em}
  .panel .desc{color:var(--sub);font-size:12.5px;margin-bottom:12px}
  .brief{display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:12px}
  .brief .left{font-size:14px;font-weight:600}
  .brief .right{font-family:'IBM Plex Mono',monospace;font-size:12px;color:var(--sub)}
  .grid{display:grid;grid-template-columns:repeat(4,1fr);gap:12px;margin-bottom:18px}
  @media(max-width:800px){.grid{grid-template-columns:repeat(2,1fr)}}
  .card{background:linear-gradient(180deg, rgba(14,24,35,.98), rgba(7,14,22,.97));border:1px solid var(--line);border-radius:14px;padding:16px;box-shadow:inset 0 1px 0 rgba(255,255,255,.03)}
  .card .n{font-family:'IBM Plex Mono',monospace;font-size:26px;font-weight:700;line-height:1.05}
  .card .l{font-size:11px;letter-spacing:.12em;text-transform:uppercase;color:var(--sub);margin-top:8px}
  .card.crit{border-color:rgba(255,100,124,.38);box-shadow:inset 0 1px 0 rgba(255,100,124,.08),0 0 0 1px rgba(255,100,124,.06)}
  .card.high{border-color:rgba(255,157,92,.32);box-shadow:inset 0 1px 0 rgba(255,157,92,.08),0 0 0 1px rgba(255,157,92,.05)}
  .card.med{border-color:rgba(244,201,102,.3);box-shadow:inset 0 1px 0 rgba(244,201,102,.08),0 0 0 1px rgba(244,201,102,.05)}
  .card.low{border-color:rgba(78,229,154,.3);box-shadow:inset 0 1px 0 rgba(78,229,154,.08),0 0 0 1px rgba(78,229,154,.05)}
  .card.crit .n{color:var(--crit)}
  .card.high .n{color:var(--high)}
  .card.med .n{color:var(--med)}
  .card.low .n{color:var(--low)}
  .two-col{display:grid;grid-template-columns:1.1fr .9fr;gap:18px}
  @media(max-width:900px){.two-col{grid-template-columns:1fr}}
  .matrix{display:grid;grid-template-columns:90px repeat(3,1fr);gap:6px}
  .mcell,.mhead,.mlabel{border-radius:8px}
  .mhead{font-family:'IBM Plex Mono',monospace;font-size:10.5px;color:var(--sub);display:flex;justify-content:center;align-items:center;text-transform:uppercase;letter-spacing:.06em;padding:8px 6px}
  .mlabel{font-family:'IBM Plex Mono',monospace;font-size:10.5px;color:var(--sub);display:flex;align-items:center;justify-content:flex-end;padding-right:8px;text-transform:uppercase}
  .mcell{border:1px solid rgba(255,255,255,.05);padding:10px 8px;min-height:58px;display:flex;flex-direction:column;justify-content:center;align-items:center;text-align:center;font-size:12px;background:rgba(255,255,255,.03)}
  .mcell .ids{font-family:'IBM Plex Mono',monospace;font-size:12px;font-weight:700;margin-top:4px}
  .mcell.empty{color:var(--sub);opacity:.6}
  .mcell.crit{background:rgba(255,100,124,.12);border-color:rgba(255,100,124,.24);color:var(--crit)}
  .mcell.high{background:rgba(255,157,92,.12);border-color:rgba(255,157,92,.24);color:var(--high)}
  .mcell.med{background:rgba(244,201,102,.12);border-color:rgba(244,201,102,.24);color:var(--med)}
  .mcell.low{background:rgba(78,229,154,.12);border-color:rgba(78,229,154,.24);color:var(--low)}
  .path{display:flex;align-items:stretch;overflow-x:auto;gap:10px;padding:4px 0}
  .pstep{flex:1;min-width:160px;position:relative;padding:12px 13px;border-radius:12px;background:linear-gradient(180deg, rgba(255,255,255,.04), rgba(255,255,255,.02));border:1px solid rgba(72,214,255,.12)}
  .pstep .pnum{font-family:'IBM Plex Mono',monospace;font-size:10px;color:var(--accent);margin-bottom:6px}
  .pstep .pfind{font-family:'IBM Plex Mono',monospace;font-size:11px;color:var(--sub);margin-bottom:5px}
  .pstep .paction{font-size:12.5px;line-height:1.42}
  .pstep.critical{border-color:rgba(255,100,124,.3)}
  .host-table{width:100%;border-collapse:collapse;font-size:12.5px}
  .host-table th{font-family:'IBM Plex Mono',monospace;font-size:10.5px;letter-spacing:.08em;text-transform:uppercase;color:var(--accent);text-align:left;padding:8px 10px;border-bottom:1px solid var(--line)}
  .host-table td{padding:9px 10px;border-bottom:1px solid var(--line);vertical-align:top}
  .host-table tr:last-child td{border-bottom:none}
  .host-chip{display:inline-block;font-family:'IBM Plex Mono',monospace;font-size:10.5px;padding:4px 8px;border-radius:999px;border:1px solid var(--line);color:var(--mono);margin-right:6px;margin-bottom:6px}
  .host-card{border:1px solid rgba(72,214,255,.14);border-radius:12px;padding:12px 12px 10px;margin-bottom:10px;background:linear-gradient(180deg, rgba(255,255,255,.035), rgba(255,255,255,.02));box-shadow:inset 0 1px 0 rgba(255,255,255,.03)}
  .host-head{display:flex;justify-content:space-between;align-items:flex-start;gap:12px;margin-bottom:8px}
  .host-title{font-size:14px;font-weight:700}
  .host-meta{font-size:11px;color:var(--sub);margin-top:4px;font-family:'IBM Plex Mono',monospace}
  .host-badge{font-family:'IBM Plex Mono',monospace;font-size:10.5px;padding:4px 8px;border-radius:999px;border:1px solid var(--line);white-space:nowrap}
  .host-badge.crit{color:var(--crit);border-color:rgba(255,100,124,.28)}
  .host-badge.high{color:var(--high);border-color:rgba(255,157,92,.28)}
  .host-badge.med{color:var(--med);border-color:rgba(244,201,102,.28)}
  .host-badge.low{color:var(--low);border-color:rgba(78,229,154,.28)}
  .host-tags{display:flex;gap:8px;flex-wrap:wrap;margin:8px 0 10px}
  .tag{font-family:'IBM Plex Mono',monospace;font-size:10.5px;padding:4px 7px;border-radius:999px;background:rgba(255,255,255,.04);color:var(--mono);border:1px solid rgba(255,255,255,.06)}
  .host-finding{border-top:1px solid rgba(255,255,255,.08);padding-top:8px;margin-top:8px}
  .host-finding:first-of-type{border-top:none;padding-top:0;margin-top:0}
  .hf-top{display:flex;justify-content:space-between;align-items:center;gap:10px;margin-bottom:4px}
  .hf-title{font-size:13px;font-weight:600}
  .hf-meta{font-size:11px;color:var(--sub);font-family:'IBM Plex Mono',monospace}
  .sev-pill{font-family:'IBM Plex Mono',monospace;font-size:10.5px;padding:3px 7px;border-radius:999px;border:1px solid var(--line)}
  .sev-pill.crit{color:var(--crit);border-color:rgba(255,100,124,.28)}
  .sev-pill.high{color:var(--high);border-color:rgba(255,157,92,.28)}
  .sev-pill.med{color:var(--med);border-color:rgba(244,201,102,.28)}
  .sev-pill.low{color:var(--low);border-color:rgba(78,229,154,.28)}
  .filters{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:10px}
  .chip{font-family:'IBM Plex Mono',monospace;font-size:11px;padding:6px 10px;border-radius:999px;border:1px solid var(--line);color:var(--sub);cursor:pointer;transition:.2s}
  .chip.active{color:#031016;font-weight:700}
  .chip[data-sev="all"].active{background:var(--accent)}
  .chip[data-sev="Critical"].active{background:var(--crit)}
  .chip[data-sev="High"].active{background:var(--high)}
  .chip[data-sev="Medium"].active{background:var(--med)}
  .chip[data-sev="Low"].active{background:var(--low)}
  .frow{border:1px solid rgba(72,214,255,.12);border-radius:10px;padding:10px 12px;margin-bottom:8px;background:rgba(255,255,255,.025)}
  .frow .top{display:flex;justify-content:space-between;align-items:center;gap:10px}
  .frow .title{font-size:13px;font-weight:600}
  .frow .meta{font-size:11px;color:var(--sub);font-family:'IBM Plex Mono',monospace;margin-top:4px}
  .empty-state{text-align:center;padding:22px 10px;color:var(--sub);font-size:13px}
  footer{text-align:center;color:var(--sub);font-size:11px;margin-top:24px;font-family:'IBM Plex Mono',monospace}
</style>
</head>
<body>
<div class="wrap">

  <header>
    <div>
      <div class="eyebrow">TVA ANALYSIS TERMINAL · INTERNAL ASSESSMENT</div>
      <h1 id="reportTitle">TVA Internal Security Assessment</h1>
      <div class="sub" id="reportSub">Demo data loaded — upload your own <span class="mono">final_report.json</span> from the pipeline to replace it.</div>
    </div>
    <div class="upload">
      <span class="badge" id="metaBadge">SAMPLE DATA</span>
      <label for="fileInput">↑ Load final_report.json</label>
      <input type="file" id="fileInput" accept=".json">
    </div>
  </header>

  <div class="panel" style="padding:18px 20px 16px; margin-bottom:20px;">
    <div style="display:flex;justify-content:space-between;flex-wrap:wrap;gap:12px;align-items:center;">
      <div>
        <div class="eyebrow" style="margin-bottom:4px">Operational Brief</div>
        <div style="font-size:14px;color:var(--text);font-weight:600">Assessment posture: <span id="briefStatus" style="color:var(--accent)">Monitoring</span></div>
      </div>
      <div style="font-family:'IBM Plex Mono',monospace;font-size:12px;color:var(--sub);text-align:right">
        <div id="briefMeta">No live report loaded</div>
        <div id="briefTime">Awaiting data</div>
      </div>
    </div>
  </div>

  <div class="grid">
    <div class="card crit"><div class="n" id="cCrit">0</div><div class="l">Critical</div></div>
    <div class="card high"><div class="n" id="cHigh">0</div><div class="l">High</div></div>
    <div class="card med"><div class="n" id="cMed">0</div><div class="l">Medium</div></div>
    <div class="card low"><div class="n" id="cLow">0</div><div class="l">Low</div></div>
  </div>

  <div class="two-col">
    <div class="panel">
      <h2>Risk Matrix</h2>
      <div class="desc">Findings plotted by likelihood × impact</div>
      <div class="matrix" id="matrix"></div>
    </div>
    <div class="panel">
      <h2>Severity Breakdown</h2>
      <div class="desc" id="overallDesc">Overall environment risk</div>
      <canvas id="sevChart" height="170"></canvas>
    </div>
  </div>

  <div class="panel">
    <h2>Attack Path</h2>
    <div class="desc">Chained findings — foothold to full compromise</div>
    <div class="path" id="path"></div>
  </div>

  <div class="panel">
    <h2>Host-by-Host Review</h2>
    <div class="desc">Each host is grouped with its services, open ports, and associated findings.</div>
    <div id="hostBoard"></div>
  </div>

  <div class="panel">
    <h2>All Findings</h2>
    <div class="desc">Click a row to expand full detail</div>
    <div class="filters" id="filters">
      <div class="chip active" data-sev="all">ALL</div>
      <div class="chip" data-sev="Critical">CRITICAL</div>
      <div class="chip" data-sev="High">HIGH</div>
      <div class="chip" data-sev="Medium">MEDIUM</div>
      <div class="chip" data-sev="Low">LOW</div>
    </div>
    <div id="findingsList"></div>
  </div>

  <div class="panel">
    <h2>Asset Inventory</h2>
    <div class="desc">Hosts discovered during reconnaissance</div>
    <table class="assets" id="assetsTable">
      <thead><tr><th>IP</th><th>Hostname</th><th>Open Ports</th><th>Services</th></tr></thead>
      <tbody></tbody>
    </table>
  </div>

  <footer>Generated locally in-browser · No data leaves this page · run_assessment.py pipeline</footer>
</div>

<script>
const SEV_COLORS = { Critical:'#E5484D', High:'#F2994A', Medium:'#F2C94C', Low:'#2FBF71' };
const SEV_CLASS = { Critical:'crit', High:'high', Medium:'med', Low:'low' };

function inferLikelihood(severity) {
  if (severity === 'Critical' || severity === 'High') return 'High';
  if (severity === 'Medium') return 'Medium';
  return 'Low';
}

function inferImpact(severity) {
  if (severity === 'Critical' || severity === 'High') return 'High';
  if (severity === 'Medium') return 'Medium';
  return 'Low';
}

function normalizeFinding(f) {
  const severity = f.severity || 'Low';
  return {
    ...f,
    severity,
    likelihood: f.likelihood || inferLikelihood(severity),
    impact: f.impact || inferImpact(severity),
  };
}

function normalizeData(data) {
  const findings = Array.isArray(data?.findings) ? data.findings.map(normalizeFinding) : [];
  const assets = Array.isArray(data?.assets) ? data.assets : [];
  const summary = data?.summary || {};
  const counts = { Critical: 0, High: 0, Medium: 0, Low: 0 };
  findings.forEach(f => { if (counts[f.severity] !== undefined) counts[f.severity]++; });
  return { ...data, findings, assets, summary: { ...summary, by_severity: summary.by_severity || counts } };
}

// ---- demo dataset (mirrors the sample VAPT report) ----
const SAMPLE = normalizeData({
  meta: { generated: new Date().toISOString(), target_range: "192.168.56.0/24 (lab)" },
  summary: { overall_risk_rating: "CRITICAL" },
  assets: [
    { ip:"192.168.56.10", hostname:"META-TARGET", open_ports:[21,22,23,25,139,445,3306,8180], services:[{service:"ftp"},{service:"ssh"},{service:"smb"},{service:"http-alt"}] },
    { ip:"192.168.56.20", hostname:"DC01", open_ports:[53,88,389,445,636,3389], services:[{service:"dns"},{service:"kerberos"},{service:"ldap"},{service:"smb"}] },
    { ip:"192.168.56.30", hostname:"WKS01", open_ports:[135,139,445,3389], services:[{service:"msrpc"},{service:"smb"},{service:"rdp"}] },
  ],
  findings: [
    { id:"F-01", title:"VSFTPD 2.3.4 Backdoor (Remote Code Execution)", severity:"Critical", cvss:9.8, cve:"CVE-2011-2523", host:"192.168.56.10:21", mitre:"T1190 – Exploit Public-Facing Application", likelihood:"High", impact:"High",
      description:"vsftpd 2.3.4 contains a known backdoor triggered by a \":)\" sequence in the username field, opening a root shell listener on TCP 6200.",
      evidence:"nmap -sV identified vsftpd 2.3.4 on port 21; connection to port 6200 returned an interactive root shell.",
      impact_text:"Full unauthenticated remote root compromise with zero prior credentials. Initial foothold for the attack path below.",
      remediation:"Upgrade/replace this FTP service immediately; disable anonymous/legacy FTP in favor of SFTP." },
    { id:"F-02", title:"Samba \"username map script\" Command Injection", severity:"Critical", cvss:10.0, cve:"CVE-2007-2447", host:"192.168.56.10:445", mitre:"T1210 – Exploitation of Remote Services", likelihood:"High", impact:"High",
      description:"Samba 3.0.20–3.0.25rc3 with 'username map script' enabled allows unauthenticated shell metacharacter injection via the username field.",
      evidence:"Metasploit usermap_script module returned a root-level shell.",
      impact_text:"Unauthenticated RCE as root; second independent path to full host compromise.",
      remediation:"Patch Samba beyond 3.0.25rc3 or disable 'username map script'. Restrict SMB at the network layer." },
    { id:"F-03", title:"Weak / Default Apache Tomcat Manager Credentials", severity:"High", cvss:8.1, cve:"CWE-521", host:"192.168.56.10:8180", mitre:"T1078 – Valid Accounts", likelihood:"Medium", impact:"High",
      description:"Tomcat Manager was accessible with default credentials (tomcat/tomcat), allowing WAR deployment.",
      evidence:"Manual login to /manager/html succeeded; a test WAR was deployed to confirm code execution.",
      impact_text:"Code execution under the Tomcat service account, enabling further lateral movement.",
      remediation:"Change default credentials on deployment; restrict Manager to management-network IPs." },
    { id:"F-04", title:"Unencrypted rlogin/rsh (\"r-services\")", severity:"High", cvss:7.5, cve:"CWE-287", host:"192.168.56.10:512-514", mitre:"T1021.001 – Remote Services", likelihood:"Low", impact:"High",
      description:"Legacy r-services enabled with host-based trust (~/.rhosts), allowing auth bypass for trusted source hosts.",
      evidence:"rlogin -l root from a trusted source IP returned an interactive root session, no password.",
      impact_text:"Unauthenticated root access from any trusted/spoofed source; cleartext credentials in transit.",
      remediation:"Disable r-services entirely; replace with SSH key-based authentication." },
    { id:"F-05", title:"Weak / Reused Local Administrator Password", severity:"High", cvss:8.4, cve:"CWE-521", host:"192.168.56.30 (WKS01)", mitre:"T1110 / T1078", likelihood:"Medium", impact:"High",
      description:"Credentials recovered from the initial Linux foothold were valid against the Windows local administrator account — password reuse across the environment.",
      evidence:"SMB authentication to WKS01 with the recovered credential set succeeded (CrackMapExec).",
      impact_text:"Enables lateral movement from Linux into the Windows environment. Critical link in the attack chain.",
      remediation:"Deploy LAPS for unique randomized local admin passwords; enforce no-reuse policy." },
    { id:"F-06", title:"SMB Signing Disabled (NTLM Relay Exposure)", severity:"Medium", cvss:6.8, cve:"CWE-300", host:"192.168.56.30, 192.168.56.20", mitre:"T1557.001 – AiTM Relay", likelihood:"High", impact:"Medium",
      description:"SMB signing disabled on the domain-joined workstation, allowing NTLM auth attempts to be relayed rather than merely captured.",
      evidence:"ntlmrelayx relayed a captured auth attempt from WKS01 to DC01, resulting in a valid session.",
      impact_text:"Allows an attacker with only network access to relay captured auth and gain access as the relayed user.",
      remediation:"Enforce SMB signing via GPO domain-wide; disable LLMNR/NBT-NS; enable EPA." },
    { id:"F-07", title:"Legacy SMBv1 Protocol Enabled", severity:"Medium", cvss:5.9, cve:"CWE-477", host:"192.168.56.10, .30", mitre:"T1210", likelihood:"High", impact:"Medium",
      description:"SMBv1 found enabled on multiple hosts — deprecated, lacks modern integrity protections.",
      evidence:"nmap smb-protocols script confirmed SMBv1 support.",
      impact_text:"Increases attack surface for credential relay and known RCE exploit classes.",
      remediation:"Disable SMBv1 via GPO/feature removal after confirming no legacy dependency." },
    { id:"F-08", title:"Unauthenticated NFS Share, World-Writable", severity:"Low", cvss:3.7, cve:"CWE-732", host:"192.168.56.10:2049", mitre:"T1039", likelihood:"High", impact:"Low",
      description:"NFS export configured with no host restrictions and world-writable permissions.",
      evidence:"showmount -e confirmed the export; a test file was written from an unauthenticated client.",
      impact_text:"Enables data tampering; potential payload staging location.",
      remediation:"Restrict NFS exports to authorized hosts; apply read-only unless write is required." },
  ],
  attack_path: [
    { step:1, finding:"F-02", action:"Gain unauthenticated root shell on the Linux host via Samba username-map-script." },
    { step:2, finding:"—", action:"Harvest local credential material from the compromised host." },
    { step:3, finding:"F-05", action:"Reuse harvested credentials against the Windows local admin account." },
    { step:4, finding:"F-06", action:"Relay captured NTLM auth from workstation to Domain Controller." },
    { step:5, finding:"—", action:"Enumerate AD, identify privilege-escalation path to Domain Admin." },
    { step:6, finding:"—", action:"Achieve Domain Administrator — full internal compromise." },
  ],
});

let currentData = normalizeData({ summary: { overall_risk_rating: "NO DATA" }, assets: [], findings: [], attack_path: [] });
let activeFilter = "all";
let chart = null;

function render(data) {
  currentData = normalizeData(data);
  const findings = currentData.findings || [];
  const counts = { Critical:0, High:0, Medium:0, Low:0 };
  findings.forEach(f => { if (counts[f.severity] !== undefined) counts[f.severity]++; });

  document.getElementById("cCrit").textContent = counts.Critical;
  document.getElementById("cHigh").textContent = counts.High;
  document.getElementById("cMed").textContent = counts.Medium;
  document.getElementById("cLow").textContent = counts.Low;

  const overall = (currentData.summary && currentData.summary.overall_risk_rating) ||
    (counts.Critical ? "CRITICAL" : counts.High ? "HIGH" : counts.Medium ? "MEDIUM" : "LOW");
  document.getElementById("overallDesc").textContent = `Overall environment risk: ${overall}`;
  document.getElementById("briefStatus").textContent = overall;
  document.getElementById("briefStatus").style.color = overall === 'CRITICAL' ? 'var(--crit)' : overall === 'HIGH' ? 'var(--high)' : overall === 'MEDIUM' ? 'var(--med)' : 'var(--low)';

  if (currentData.summary?.total_assets_scanned != null) {
    document.getElementById("reportSub").textContent = `Assets scanned: ${currentData.summary.total_assets_scanned} • Findings: ${currentData.summary.total_findings || 0}`;
    document.getElementById("briefMeta").textContent = `Assets: ${currentData.summary.total_assets_scanned} • Services: ${currentData.summary.total_services_detected || 0}`;
    document.getElementById("briefTime").textContent = `Generated: ${currentData.meta?.vuln_check_generated || currentData.meta?.generated || 'unknown'}`;
  }

  renderChart(counts);
  renderMatrix(findings);
  renderPath(currentData.attack_path || []);
  renderHosts(currentData);
  renderFindings(findings);
  renderAssets(currentData.assets || []);
}

function renderChart(counts) {
  const ctx = document.getElementById("sevChart");
  if (chart) chart.destroy();
  chart = new Chart(ctx, {
    type: "doughnut",
    data: {
      labels: ["Critical","High","Medium","Low"],
      datasets: [{
        data: [counts.Critical, counts.High, counts.Medium, counts.Low],
        backgroundColor: [SEV_COLORS.Critical, SEV_COLORS.High, SEV_COLORS.Medium, SEV_COLORS.Low],
        borderColor: "#10141B", borderWidth: 3,
      }]
    },
    options: {
      plugins: { legend: { position: "bottom", labels: { color: "#8B96A8", font: { family: "IBM Plex Mono", size: 11 }, boxWidth: 10, padding: 14 } } },
      cutout: "68%",
    }
  });
}

function bucket(findings, likelihood, impact) {
  return findings.filter(f => (f.likelihood||"Medium") === likelihood && (f.impact||"Medium") === impact);
}
function worstSev(list) {
  const order = ["Critical","High","Medium","Low"];
  for (const s of order) if (list.some(f => f.severity === s)) return s;
  return null;
}
function renderMatrix(findings) {
  const rows = ["High","Medium","Low"];
  const cols = ["Low","Medium","High"];
  let html = `<div class="mhead"></div>`;
  cols.forEach(c => html += `<div class="mhead">${c} Impact</div>`);
  rows.forEach(r => {
    html += `<div class="mlabel">${r}</div>`;
    cols.forEach(c => {
      const items = bucket(findings, r, c);
      const sev = worstSev(items);
      const cls = sev ? SEV_CLASS[sev] : "empty";
      html += `<div class="mcell ${cls}">
        <div>${items.length ? items.length + " finding" + (items.length>1?"s":"") : "—"}</div>
        ${items.length ? `<div class="ids">${items.map(i=>i.id).join(", ")}</div>` : ""}
      </div>`;
    });
  });
  document.getElementById("matrix").innerHTML = html;
}

function renderPath(steps) {
  if (!steps.length) { document.getElementById("path").innerHTML = `<div class="empty-state">No attack path data in this dataset.</div>`; return; }
  document.getElementById("path").innerHTML = steps.map(s => `
    <div class="pstep ${s.finding && s.finding.startsWith('F-0') && ['F-01','F-02'].includes(s.finding) ? 'critical':''}">
      <div class="pnum">STEP ${s.step}</div>
      ${s.finding && s.finding !== "—" ? `<div class="pfind">${s.finding}</div>` : ""}
      <div class="paction">${s.action}</div>
    </div>
  `).join("");
}

function getHostKey(hostValue) {
  if (!hostValue) return "unassigned";
  const text = String(hostValue).trim();
  const match = text.match(/(\d{1,3}(?:\.\d{1,3}){3})/);
  return match ? match[1] : text.split(":")[0];
}

function renderHosts(data) {
  const hostBoard = document.getElementById("hostBoard");
  const assets = Array.isArray(data?.assets) ? data.assets : [];
  const findings = Array.isArray(data?.findings) ? data.findings : [];
  const hostMap = new Map();

  assets.forEach(asset => {
    const key = asset.ip || `host-${asset.hostname || Math.random()}`;
    hostMap.set(key, {
      ip: asset.ip || "unknown",
      hostname: asset.hostname || "—",
      open_ports: asset.open_ports || [],
      services: (asset.services || []).map(s => typeof s === 'string' ? s : (s.service || s.name || 'unknown')).filter(Boolean),
      findings: []
    });
  });

  findings.forEach(finding => {
    const key = getHostKey(finding.host || "");
    if (!hostMap.has(key)) {
      hostMap.set(key, {
        ip: key,
        hostname: key,
        open_ports: [],
        services: [],
        findings: []
      });
    }
    hostMap.get(key).findings.push(normalizeFinding(finding));
  });

  const hosts = Array.from(hostMap.values()).sort((a, b) => {
    const aCount = a.findings.length;
    const bCount = b.findings.length;
    return bCount - aCount || a.ip.localeCompare(b.ip);
  });

  if (!hosts.length) {
    hostBoard.innerHTML = `<div class="empty-state">No host data available yet.</div>`;
    return;
  }

  hostBoard.innerHTML = hosts.map(host => {
    const sevCounts = { Critical: 0, High: 0, Medium: 0, Low: 0 };
    host.findings.forEach(f => { if (sevCounts[f.severity] !== undefined) sevCounts[f.severity]++; });
    const topSeverity = Object.entries(sevCounts).sort((a, b) => b[1] - a[1])[0]?.[0] || 'Low';
    const findingMarkup = host.findings.length ? host.findings.map(f => `
      <div class="host-finding">
        <div class="hf-top">
          <div class="hf-title">${f.title}</div>
          <span class="sev-pill ${SEV_CLASS[f.severity] || 'low'}">${f.severity}</span>
        </div>
        <div class="hf-meta">${f.host || host.ip} · CVSS ${f.cvss ?? 'n/a'} · ${f.cve || 'n/a'}</div>
        <div style="margin-top:6px;font-size:12.5px;color:var(--text);line-height:1.45">${f.description || ''}</div>
      </div>
    `).join('') : `<div class="host-empty">No findings matched this host from the current dataset.</div>`;

    return `
      <div class="host-card">
        <div class="host-head">
          <div>
            <div class="host-title">${host.hostname && host.hostname !== host.ip ? `${host.hostname} · ${host.ip}` : host.ip}</div>
            <div class="host-meta">Open ports: ${(host.open_ports || []).join(', ') || 'none'} · Findings: ${host.findings.length}</div>
          </div>
          <div class="host-badge">${topSeverity}</div>
        </div>
        <div class="host-tags">
          ${(host.services || []).length ? host.services.map(s => `<span class="tag">${s}</span>`).join('') : '<span class="tag">No services identified</span>'}
        </div>
        <div>${findingMarkup}</div>
      </div>
    `;
  }).join('');
}

function renderFindings(findings) {
  const list = activeFilter === "all" ? findings : findings.filter(f => f.severity === activeFilter);
  const el = document.getElementById("findingsList");
  if (!list.length) { el.innerHTML = `<div class="empty-state">No findings match this filter.</div>`; return; }
  el.innerHTML = list.map(f => `
    <div class="frow" data-id="${f.id}">
      <div class="fhead">
        <div class="fid">${f.id}</div>
        <span class="sevdot ${SEV_CLASS[f.severity]}"></span>
        <div class="ftitle">${f.title}</div>
        <div class="fcvss">CVSS ${f.cvss ?? "n/a"}</div>
        <div class="fchev">▶</div>
      </div>
      <div class="fbody"><div class="fbody-inner">
        <div class="fmeta">
          <span><b>CVE:</b> ${f.cve || "n/a"}</span>
          <span><b>Host:</b> ${f.host || "n/a"}</span>
          <span><b>MITRE:</b> ${f.mitre || "n/a"}</span>
          ${f.status ? `<span><b>Status:</b> ${f.status}</span>` : ""}
        </div>
        <div class="fsection"><div class="lbl">Description</div><p>${f.description || ""}</p></div>
        ${f.evidence ? `<div class="fsection"><div class="lbl">Evidence</div><p>${f.evidence}</p></div>` : ""}
        <div class="fsection"><div class="lbl">Impact</div><p>${f.impact_text || f.impact || ""}</p></div>
        <div class="fsection"><div class="lbl">Remediation</div><p>${f.remediation || ""}</p></div>
      </div></div>
    </div>
  `).join("");
  el.querySelectorAll(".fhead").forEach(h => h.addEventListener("click", () => h.parentElement.classList.toggle("open")));
}

function renderAssets(assets) {
  const tbody = document.querySelector("#assetsTable tbody");
  if (!assets.length) { tbody.innerHTML = `<tr><td colspan="4" style="font-family:Inter;color:var(--sub)">No asset data available.</td></tr>`; return; }
  tbody.innerHTML = assets.map(a => {
    const services = (a.services || []).map(s => typeof s === 'string' ? s : (s.service || s.name || 'unknown')).filter(Boolean);
    return `
      <tr>
        <td>${a.ip}</td>
        <td>${a.hostname || "—"}</td>
        <td>${(a.open_ports||[]).join(", ") || "—"}</td>
        <td>${services.join(", ") || "—"}</td>
      </tr>
    `;
  }).join("");
}

document.getElementById("filters").addEventListener("click", (e) => {
  const chip = e.target.closest(".chip");
  if (!chip) return;
  document.querySelectorAll(".chip").forEach(c => c.classList.remove("active"));
  chip.classList.add("active");
  activeFilter = chip.dataset.sev;
  renderFindings(currentData.findings || []);
});

document.getElementById("fileInput").addEventListener("change", (e) => {
  const file = e.target.files[0];
  if (!file) return;
  const reader = new FileReader();
  reader.onload = (evt) => {
    try {
      const data = JSON.parse(evt.target.result);
      document.getElementById("metaBadge").textContent = "LIVE DATA";
      document.getElementById("reportSub").textContent = `Loaded from ${file.name} — generated ${data.meta?.vuln_check_generated || data.meta?.generated || "unknown"}`;
      render(data);
    } catch (err) {
      alert("Couldn't parse that file — make sure it's a final_report.json from report_builder.py.\n\n" + err.message);
    }
  };
  reader.readAsText(file);
});

async function tryLoadLocalReport() {
  try {
    const response = await fetch('./final_report.json', { cache: 'no-store' });
    if (!response.ok) throw new Error('Report not found');
    const data = await response.json();
    document.getElementById("metaBadge").textContent = "LIVE DATA";
    document.getElementById("reportSub").textContent = `Loaded from final_report.json — generated ${data.meta?.vuln_check_generated || data.meta?.generated || "unknown"}`;
    render(data);
  } catch (err) {
    render(SAMPLE);
  }
}

tryLoadLocalReport();
</script>
</body>
</html>
